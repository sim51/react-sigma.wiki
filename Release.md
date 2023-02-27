# Release process

## Disable npm 2FA for publishing

If you have enabled the 2FA on npm, you have to disable it for publishing : 
```
npm profile disable-2fa
npm profile enable-2fa auth-only
```

## Publish the version 

If all the code is ready, commit it and then run those commands :

```
cd project
npm run build
npm run lerna:publish
```
Follow the instruction of lerna

## Post publish

- check the version on the example project as well as on the root and do npm install
- update @react-sigma version on the website and do npm install
- don't forget to update the changelog file
- commit
- update the code sandbox example : https://codesandbox.io/s/react-sigma-example-qlkqg8