Note: This is a work in progress. Comments and suggestions can be discussed in [this issue](https://github.com/geodesymiami/rsmas_isce/issues/42).

# RSMAS Style Guide

Unless otherwise stated, we follow [PEP 8 guidelines](https://www.python.org/dev/peps/pep-0008/) and [Google Guidelines](https://github.com/google/styleguide/blob/gh-pages/pyguide.md). We will focus mostly on RSMAS-specific coding guidelines in this doc and therefore will comment less on general Python style. The Google Guidelines are a good prerequisite to reading this doc (and great to learn from!). 

## Only Use `subprocess` When Necessary

## Use `inps` for variables / data imported from a template file

## The Function Sweet Spot

## Avoid Global Variables

## Naming Practices

`module_name`, `package_name`, `ClassName`, `method_name`, `ExceptionName`, `function_name`, `GLOBAL_CONSTANT_NAME`, `global_var_name`, `instance_var_name`, `function_parameter_name`, `local_var_name`.

As you can see, use_underscores_to_separate_words_in_most_cases. Function names, variable names, and filenames should be descriptive and avoid abbreviating. In particular, do not use abbreviations that are ambiguous or unfamiliar to readers outside your project, and do not abbreviate by deleting letters within a word.


