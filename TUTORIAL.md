**This is a tutorial on how to make an web app that uses/has:**
- Svelte 5
- Typescript
- Sass
- manifest.json (to make it installable)
- Service Worker (for offline support)
- Vercel

I assume that you already know how web app manifests and service workers work, but that you want to learn how to use these inside a Svelte project.

**1. Create a new repository in Github for your project**

**2. Create empty directory for project**
<br>On your local computer you probably have a directory that contains all of your projects. Go into that directory and create a new directory that has your project name
<br>```mkdir <your project name here>```

**3. Create project**
<br>While still in the directory that contains all your projects (not inside the directory you just created), create a Svelte + TypeScript project using Vite. This will generate the initial project structure, including the necessary configuration files and starter code
<br>```npm create vite@latest <your project name here> -- --template svelte-ts```
<br>If you run this command, the terminal will ask you for a project name, whether you want to add Vite DevTools and whether you want to install with npm and start now. I would just choose the default options.

**4. Connect project to Github**
<br>Go inside the directory of your newly created project and set up Git and connect it to Github. Type these commands one by one
<br>```git init```
<br>```git add .```
<br>```git commit -m "<your commit message here>"```
<br>```git remote add origin git@github.com:<your github username here>/<name of your repository here>.git```
<br>```git push -u origin master```

**5. Add Sass**
<br>Install Sass
<br>```npm install -D sass```
<br>Now you are able to import `.scss` files in your code

**6. Install Vite Plugin PWA**
<br>When making PWAs, there are usually two things we want to do. First, we want to make the web app installable and, second, we want to add offline support. For the former we need to have a `manifest.json` and for the latter we need a service worker. Vite Plugin PWA takes care of both by automatically generating and placing the necessary files, including the web app manifest and service worker, in the dist directory during the build process
<br>```npm install -D vite-plugin-pwa```

**7. Add icons**
The web app manifest requires icons that represent your app when it is installed on a device. Place these icon files inside the public folder. Vite Plugin PWA automatically uses this folder as the default location for static assets, including your app icons

**8. Configure Vite Plugin PWA** 
<br>Import Vite Plugin PWA and configure it in `vite.config.ts`. Below, I will explain what everything inside `VitePWA( ... )` does
```diff
+ import { VitePWA } from 'vite-plugin-pwa'

export default defineConfig({
  plugins: [
    svelte(),
+   VitePWA({
+     registerType: 'autoUpdate',
+     includeAssets: ['favicon.ico', 'icons.svg'],
+     workbox: {
+       globPatterns: ['**/*.{js,css,html,ico,png,svg,webp,woff2}']
+     },
+     manifest: {
+       name: 'SveltePWATutorial',
+       short_name: 'SPWAT',
+       description: 'A tutorial for how to set up the skeleton of a progressive web app using Svelte',
+       theme_color: '#ffffff',
+       background_color: '#ffffff',
+       display: 'standalone',
+       orientation: 'portrait',
+       start_url: '/',
+       icons: [
+         {
+           src: '/small-icon.png',
+           sizes: '192x192',
+           type: 'image/png'
+         },
+         {
+           src: '/large-icon.png',
+           sizes: '512x512',
+           type: 'image/png'
+         }
+       ]
+     }
+   })
  ],
})
```
<br>-```registerType: 'autoUpdate'``` – Automatically updates the service worker when a new version of the app is available
<br>-```includeAssets: [ ... ]``` – Specifies additional static assets that should be included in the build and precached by the service worker
<br>-```workbox: { globPatterns: [ ... ] }``` – Specifies which file types Workbox should include in the precache. I've added this explicitely, because some files didn't get precached before.
<br>-```manifest: { ... }``` - During build time, Vite Plugin PWA will create a web app manifest from this

We haven't added anything explicitely for the service worker and we don't need to. Vite Plugin PWA will automatically create a service worker file 
during build time and makes sure that the service worker is registered in the `js` files that get created during build time. Vite Plugin PWA also automatically puts
code in the service worker.
<br>A minimum service worker usually contains an array that contains the names of files that need to be cached, code that caches all of these files upon installation of the service worker and code that serves
files from the cache (and if that fails from the network) whenever a fetch request is made. By default, Vite Plugin PWA automatically writes code for this
in the service worker. Note that you can also customize this a lot and you could even write your own service worker code, but this will not be addressed in this tutorial.
<br>You maybe know that whenever a website has a service worker, the browser will check if there is an updated version of that service worker. If your
service worker file is called `sw.js`, the browser will fetch `sw.js` again. If the code inside `sw.js` has changed, it will install a new service worker.
Vite Plugin PWA makes sure that the service worker file always has the same name and, during build time, it changes the contents of this file if you changed the code in your project.

**9. Apple Touch Icon**
<br>Vite Plugin PWA doesn't automatically add an apple touch icon, so put this inside `index.html`. Make sure that your apple touch icon is inside the
`public` folder, because that is the default folder
<br>

```diff
<!doctype html>
<html lang="en">
  <head>
    ...
+    <link rel="apple-touch-icon" href="small-icon.png">
  </head>
  ...
</html>
```
**10. Deployement with Vercel**
<br>-Create a new project in vercel
-Import your project (where you see the 'import' button, not where you see the 'deploy' button). If you don't see your project, then click on the dropdown menu with your username,
click Add Github Scope, log in, scroll down, select repositories and select your repository there
- Click on the 'import' button next to your project
- In the new menu that you see, go to Build and Output Settings and make sure that Build Command is ```npm run build``` Output Directory is `dist` and Install Command is ```npm install```
- Click on Deploy

<br>Now, your project is deployed and you can visit it online. Whenever you push changes to github, Vercel automatically updates the deployement such that the new changes are visible

