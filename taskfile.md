- [Special variables](#special-variables)
- [References](#references)
____

## Special variables

- `USER_WORKING_DIR`
  * directory from which `task` was run (e.g. a subdirectory of the project)
- `ROOT_DIR`
  * directory of the root `Taskfile.yml`
- `TASKFILE_DIR`
  * directory of the `Taskfile.yml` being executed (differs from `ROOT_DIR` in
    included Taskfiles)
- `CLI_ARGS`
  * a string of all arguments that come after `--`
  * `{{ splitArgs .CLI_ARGS | first }}` can be used to retrieve the first
    argument
  * `{{ $args := splitArgs .CLI_ARGS }}{{ index $args 1 }}` can be used to
    retrieve the second argument
    + it fails with `index out of range` if fewer than two arguments are
      passed; guard it with
      `{{ if gt (len $args) 1 }}{{ index $args 1 }}{{ end }}`
- `CLI_ARGS_LIST`
  * a list of all arguments that come after `--` (already split)
  * `{{ index .CLI_ARGS_LIST 1 }}` can be used to retrieve the second argument

## References

- [Learn Go Template
  Syntax](https://developer.hashicorp.com/nomad/tutorials/templates/go-template-syntax)
