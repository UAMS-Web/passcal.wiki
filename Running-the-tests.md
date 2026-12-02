Written against the `main` branch.

The checks that run on this repository.

## The suite

`php artisan test`

## The accessibility job

The CI workflow has an `accessibility` job. It seeds a representative dataset with `A11yCiSeeder`, serves the application and runs pa11y-ci over every covered page. The build fails on any error.

## The embed check

`node tests/embed/verify-embed.mjs` loads the markup the WordPress block emits in headless Chrome and checks that events inject from PassCal. See [Feeds and widgets](Feeds-and-widgets).

## Related

*   [Accessibility gate](Accessibility-gate)
*   [Local setup](Local-setup)
