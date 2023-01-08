## Release 3.0

- Custom Website component & design system(s) management
   - [Blacklight]() (preferred) or [Storybook]()
- Enhanced shortcode usage and pattern usage decisions

## Release 2.0

- Custom [ Website Previews ](https://statamic.dev/live-preview#preview-targets)
- Custom Website form CRUD & submission management
  - Security & Validation
    - Encrypt / Decrypt
  - Saving & Storing
  - Email Notification
  - Exporting

## Release 1.0
[ Documentation ]( https://github.com/cb-jamallo/2021-CB-Demo-Statamic-Preview/wiki/Road-Map )

- User & Group general set-up
- Custom collection schema planning & design
  - Website & Website Controller creation
  - Saving & publishing
    - Apply app event listener hooks ```app/ServiceProviders/EventServiceProvider.php```
    - Apply website & Website Controller CI/CD Github commits
      - Statamic app root === main branch
      - Website build branch === ```{slug}-{target}``` @ ```app/storage/private/website-build-{target}/{slug}```
    - Publish handling ( parse, build, shortcode basics, etc...)
      - .... 
- Custom dashboard style management
  - Dashboard developer support styles
    - Apply app hooks ```app/ServiceProviders/AppServiceProvider.php```
      - See ```app/public/vendors/app/js/cp-custom-hooks.css```
      - See ```app/public/vendors/app/js/cp-custom-website-form.css```
      - See ```app/public/vendors/app/js/cp-custom-hooks.js```
