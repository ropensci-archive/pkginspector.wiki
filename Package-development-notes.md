![function dependencies](https://github.com/jtr13/images/blob/master/pkginspector2.png)

### Changes to functions created at #unconf18
(not including bug fixes, new functions)

6/6/18

`rev_fn_summary` leaves out the `f_args` column if pkg isn't installed [(#11)] (https://github.com/ropenscilabs/pkginspector/pull/11)

* `rev_args` now is the only function that calls `check_if_installed`
