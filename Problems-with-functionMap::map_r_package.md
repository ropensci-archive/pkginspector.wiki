### Examples of functions missed by `functionMap::map_r_package()`

**`skimr::missing_levels`** [search results](https://github.com/ropenscilabs/skimr/search?q=missing_levels&unscoped_q=missing_levels)

  * `check <- purrr::map2_lgl(values, nms, missing_levels)`

**`skimr::pander_impl`**  [search results](https://github.com/ropenscilabs/skimr/search?q=pander_impl&unscoped_q=pander_impl)

  * `dplyr::do(grouped, skim_render(., grps, pander_impl, caption))`

**`skimr::print_impl`** [search results](https://github.com/ropenscilabs/skimr/search?q=print_impl&unscoped_q=print_impl)

  * `dplyr::do(grouped, skim_render(., grps, print_impl, ...))`

  * `skim_render(x, groups = as.null(), print_impl, ...)`

### Examples of functions picked up that probably shouldn't be

`_` appears as a function in many, but not all, packages (easy to filter out)

**`purrr::lift_dv`**

  * `do.call("..f", c(.x, defaults, list(...)))`   (picked up as `???::..f`)
