Firstly if you have enabled the 2FA on npm, you have to disable it for writes : 
```
npm profile disable-2fa
npm profile enable-2fa auth-only
```

Then when all code is ready commit it

Run those commands :
```
npm run build
npm run lerna:publish
```

Then : 
- check the version on the example project as well as on the root and do npm install
- update @react-sigma version on the website and do npm install
- don't forget to update the changelog file
- commit
