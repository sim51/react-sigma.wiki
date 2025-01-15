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
npm run lerna:version
npm run clean
npm run build
npm run lerna:publish
```
Follow the instruction of lerna

## Post publish

- Change versions: `npm run lerna:version 4.0.4 -- --force-publish --no-push --no-git-tag-version`
- don't forget to update the changelog file
- commit
- update the code sandbox example : https://codesandbox.io/s/react-sigma-example-qlkqg8