<br /><br />
## TO-DOs UPON FINAL 1.0 DEPLOYMENT
1. Set-up the process domain registration and hosting - pref GoDaddy for domain's and Netlify for hosting
2. Update proper Git, Git Account, Git provider, and Git Repo info in configuration


<br /><br />
# Statamic Registrar & Hosting

# Statamic Set-up & Configuration

1. Install all statamic system requirements
   - Laravel ^8.73.0
   - Composer ^2.19
   - [ Guzzle ](https://statamic.dev/email#drivers)
2. Install all website build requirements
   - PHP ^8.0.8
   - Node ^16.18.0
   - NPM ^8.19.2
   - NVM ^0.39.2

<br /><br />
# Website Registrar & Hosting

<br /><br />
# Website Set-up

1. **Navigate to** ```Content -> Collections -> Website``` in the main nav

2. **Select Create Entry** button in upper right

3. **Select the 'Domain' tab** in the main content area
   - **Create a Title**: Enter the domain to the website. ex: ```castlebranch.com```
   - **Create a Slug**: Enter the 'slug' to match the domain. ex: ```castlebranch-com```
      - Notes:
          - Should automatically be entered.
          - **This cannot be changed later w/o developer support**
   - **Create a Title Alias**: Enter a title replacement. ex: ```Home```
      - Notes:
          - An alias is best used for home pages or other pages where the title is required to be different than the title for seo or user-experience purposes.

4. **Select Save Changes** to create your website.

5. **Navigate to** ```Content -> Collections -> Website Controller```

6. **Repeat Steps 2 & 3** above

7. **Select Save Changes** to create your Website Controller.


<br /><br />
# Website Configuration


## Netlify


#### Netlify CI/CD
1. **Log into Netlify** CastleBranch account

2. **Navigate to Sites** in the main nav

3. **Select Add Site** button in the content area
    - **Choose Add from existing project**

4. **Select the Github option** as the Git provider

5. **Pick the provide**

6. **Select the Owner** & the **Branch to deploy**

7. **Add the base directory** 
   - ex: ```/storage/app/private/website-build-{environment}/{slug}```

8. **Add the build command** ```npm run {environment}``` 
   - Example: ```npm run development```
   - Options: [ local, development, stage, preview, production ]

9. **Add the publish directory**
   - ex: ```/storage/app/private/website-build-{environment}/{slug}/build```

10. **Select Advanced** as required
   - **Add env variables** as required
   - **Add functions directory** as required

11. **Select Deploy Site** button to finish

12. **Navigate to Overview**
   - **Navigate to Site Settings**
   - **Change this Name** to the domain for production url or ```{slug}-{environment}``` for local, development, stage, and previews
      - Temporary URLs - ex: ```{slug}-{environment}.netlify.app``` would be the sites' domain
      - Registered URLs - ex: ```{slug}-{environment}.{domain}``` would be the sites' domain


#### Statamic
1. **Navigate to** ```Content -> Collections -> Website Controller```

2. **Select a domain**

3. **Select the Local environment**

<br /><br />
# Templates