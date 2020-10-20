
I am still trying to understand exactly how this calculation works, but it seems to that your knight's strength/morale is determined by a minimum base value, plus the number of gold bars you have stored (in castle, military buildings, and warehouses).   The enemy's strength is calculated the same way.  The total amount of gold ore that exists in the map is considered, along with the number of players.  However, I am not sure how this is factored.  Knights defending a building clearly have a huge advantage versus attacking knights, but this seems to erode as the game progresses.



`void`
`Player::update_knight_morale() {`
  `unsigned int inventory_gold = 0;`
  `unsigned int military_gold = 0;`

  `/* Sum gold collected in inventories */`
  `for (Inventory *inventory : game->get_player_inventories(this)) {`
    `inventory_gold += inventory->get_count_of(Resource::TypeGoldBar);`
  `}`

  `/* Sum gold deposited in military buildings */`
  `for (Building *building : game->get_player_buildings(this)) {`
    `military_gold += building->military_gold_count();`
  `}`

  `unsigned int depot = inventory_gold + military_gold;`
  `gold_deposited = inventory_gold + military_gold;`

  `/* Calculate according to gold collected. */`
  `unsigned int total_gold = game->get_gold_total();`
  `if (total_gold != 0) {`
    `while (total_gold > 0xffff) {`
      `total_gold >>= 1;`
      `depot >>= 1;`
    `}`
    `depot = std::min(depot, total_gold-1);`
    `knight_morale = 1024 + (game->get_gold_morale_factor() * depot)/total_gold;`
  `} else {`
    `knight_morale = 4096;`
  `}`

  `/* Adjust based on castle score. */`
  `if (castle_score < 0) {`
    `knight_morale = std::max(1, knight_morale - 1023);`
  `} else if (castle_score > 0) {`
    `knight_morale = std::min(knight_morale + 1024 * castle_score, 0xffff);`
  `}`

  `unsigned int military_score = total_military_score;`
  `unsigned int morale = knight_morale >> 5;`
  `while (military_score > 0xffff) {`
    `military_score >>= 1;`
    `morale <<= 1;`
  `}`

  `/* Calculate fractional score used by AI */`
  `unsigned int player_score = (military_score * morale) >> 7;`
  `unsigned int enemy_score = game->get_enemy_score(this);`

  `while (player_score > 0xffff && enemy_score > 0xffff) {`
    `player_score >>= 1;`
    `enemy_score >>= 1;`
  `}`
