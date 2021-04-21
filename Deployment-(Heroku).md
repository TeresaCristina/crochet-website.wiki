### Steps:

1. In the package.json, copy:

```
"@angular/cli”: “x.x.x”,
"@angular/compiler-cli": "^x.x.x",
"typescript": "~x.x.x"
```

from devDependencies to dependencies. Under “scripts”, add:

```
"heroku-postbuild": "ng build --prod"
```

And add the correct versions for:

```
"engines": {
    "node": "x.x.x",
    "npm": "x.x.x"
  }
```
Change the start comand:

```
"start": "node server.js"
```

2. Install the following packages:

```
npm install @angular/cli@latest @angular/compiler-cli --save-dev
npm install enhanced-resolve@3.3.0 --save-dev
npm install express path --save
```

3. Create a server.js in the application`s root with the following:

```
//Install express server
const express = require('express');
const path = require('path');

const app = express();

// Serve only the static files form the dist directory
app.use(express.static(__dirname + '/dist/crochet-client')); //you can find out the name for this folder using ng build locally

app.get('/*', function(req,res) {
    
res.sendFile(path.join(__dirname+'/dist/crochet-client/index.html'));
});

// Start the app by listening on the default Heroku port
app.listen(process.env.PORT || 4200);
```

4. Create a Procfile in the application`s root with the following: (optional)

```
web: node ./server.js
```

5. Check locally use:

```
heroku local web
```

5. To see log files of past builds:

```
heroku logs --tail --app itch-for-stitch //this is your app`s name
```

6. Possible issues for errors:

* the /dist name is wrong
* the budget for components needs to be bigger
