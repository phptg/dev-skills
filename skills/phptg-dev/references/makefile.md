# Makefile

- Do not take Makefiles from other packages as examples; follow this document.
- When a package already has a `Makefile`, check it against the templates and fix actual differences only. Do not
  rewrite it just because it cosmetically deviates from the templates.

## help

Prints the available targets with their descriptions. It is the default goal, so `make` without arguments runs it.

- `.DEFAULT_GOAL := help` is the first line of the file; blank lines separate the first line and the targets from
  each other
- `help` is the last target
- The file is self-documented: the rule line of every target ends with `## description`, and `help` prints the
  target and description pairs

```makefile
# Output the help for each task, see https://marmelab.com/blog/2016/02/29/auto-documented-makefile.html
help: ## This help.
	@awk 'BEGIN {FS = ":.*?## "} /^[a-zA-Z_-]+:.*?## / {printf "\033[36m%-30s\033[0m %s\n", $$1, $$2}' $(MAKEFILE_LIST)
```
