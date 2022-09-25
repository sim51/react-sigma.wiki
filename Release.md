WHen all code is ready commit it

Then run those commands :
```
npm profile disable-2fa
npm run build
npm run lerna:publish
npm profile enable-2fa auth-only
```

Then : 
- check the version on the example project as well as on the root, delete package-lock.json, and do npm install
- update @react-sigma version on the website, delete package-lock.json, and do npm install
- don't forget to update the changelog file
- commit
