Om je mijn React app online te gooien moet je nog een aantal stappen volgen.  
Ik vind github pages erg fijn werken dus heb het via github pages gedaan.

Ik heb [deze guide](https://create-react-app.dev/docs/deployment/) gevolgd.

In mijn `package.json` heb ik volgende code toegevoegd:
```json
"homepage": "https://jelmerovereem.github.io/frontend-applications",
"scripts": {
    "predeploy": "npm run build",
    "deploy": "gh-pages -d build"
{
```

Daarna heb ik gh-pages als npm package geïnstalleerd; `npm install --save gh-pages`.

Om dan echt te deployen run je: `npm run deploy`.  
![](https://res.cloudinary.com/practicaldev/image/fetch/s--nLcRus4E--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/fsjvc2avaib2mskxqawa.png)  
[bron](https://dev.to/yuribenjamin/how-to-deploy-react-app-in-github-pages-2a1f)

Uiteindelijk nog in settings van je repo -> github pages en dan de branch `gh-pages` instellen.