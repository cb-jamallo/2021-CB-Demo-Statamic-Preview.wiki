## Release 3.0

- Website component & design system(s) management

## Release 2.0

- Website form CRUD & submission management
  - Security & Validation
    - Encrypt / Decrypt
  - Saving & Storing
  - Email Notification
  - Exporting

## Release 1.0
[ Documentation ]( https://github.com/cb-jamallo/2021-CB-Demo-Statamic-Preview/wiki/Road-Map )

<br /><br />
- User & Group general set-up
- Collection schema planning & design
  - Website & Website Controller creation
  - Saving & publishing
    - Apply app event listener hooks ```app/ServiceProviders/EventServiceProvider.php```
    - Apply website & Website Controller CI/CD Github commits
      - Statamic app root === main branch
      - Website build branch === ```{slug}-{target}``` @ ```app/storage/private/website-build-{target}/{slug}```
    - Publish handling ( parse, build, shortcode basics, etc...)
      - .... 
- Dashboard style management
  - Dashboard developer support styles
    - Apply app hooks ```app/ServiceProviders/AppServiceProvider.php```
      - See ```app/public/vendors/app/js/cp-custom-hooks.css```
      - See ```app/public/vendors/app/js/cp-custom-website-form.css```
      - See ```app/public/vendors/app/js/cp-custom-hooks.js```
