This page details the procedure to deploy the most updated version of the React App to gh-pages.

## Create an npm build
1. Go to the `beta` branch: `git checkout beta`

2. Pull the latest `beta` branch: `git pull`

3. Navigate into the `web-client` directory: `cd web-client`

4. Create an npm build: `npm run build`
* If creating a beta build, specify `npm run build:beta`, likewise if a production build, then `npm run build:production`

5. Optionally, run preview: `npm run preview`

## Update the code files to be deployed
6. If there are no issues with the build or preview, switch to the `gh-pages` branch: `git checkout gh-pages`

7. Navigate back up to the top-level directory in GRNsight: `cd ..`

8. Delete the outdated assets from the `react-thesis-4081` directory: `git rm -f react-thesis-4081/assets/*`

9. Copy over the new asset files from your new build: `cp -r web-client/dist/assets react-thesis-4081/`

10. Copy over the new index.html file into the `react-thesis-4081` directory: `cp web-client/dist/index.html react-thesis-4081`

## Wrapping up and deploying
11. Check that everything was copied over and added correctly: `git status`

12. If all is well, stage the whole `react-thesis-4081` folder to be committed and push.
> ```
> git add react-thesis-4081
> git commit -m "INSERT COMMIT MESSAGE HERE"
> git push
> ```

13. Head over to the "Actions" tab on Github, wait for your deployment to (hopefully) go green, and view your newly deployed version of the React Web App at: [https://dondi.github.io/GRNsight/react-thesis-4081/](https://dondi.github.io/GRNsight/react-thesis-4081/)