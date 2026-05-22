# Campus Chase - TODO

- [x] Fix build-stopping JS errors in `src/App.vue`
  - [x] Align state variable names (`teachers`, `teacherSpawns`, `teacherLoopId`) with template and logic
  - [x] Fix `parseLevel()` teacher spawn parsing (undefined `nextObstacle`)
  - [x] Fix `maybeEat()` to correctly handle BOOK vs POWER (remove duplicate POWER branch)
  - [x] Ensure collision logic uses correct teacher refs
  - [x] Ensure all identifiers used in template/script exist
- [x] Run `npm run build` to confirm it compiles
- [ ] (Optional) Run `npm run dev` smoke test for win/lose


