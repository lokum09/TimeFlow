- mkdir my-first-extension
- npm init -y
- npm install azure-devops-extension-sdk --save

- npx tfx-cli extension create


    //"tfx:dev": "npm run compile:dev && set /p token=<.token && npx tfx-cli extension publish --share-with lokum09 --rev-version --token %token% --manifest-globs vss-extension.json ./"