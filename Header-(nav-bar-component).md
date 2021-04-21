### Using [Bootstrap](https://getbootstrap.com/docs/4.0/getting-started/introduction/):

```
npm install --save bootstrap
```

Add to angular.json:

```

"styles": [
           ...
           "node_modules/bootstrap/dist/css/bootstrap.min.css"
          ],

(...)

"scripts": [
            ...
            "node_modules/bootstrap/dist/js/bootstrap.min.js"
           ]
```

Add to index.htm:

```
<head>
  (...)
  <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0/css/bootstrap.min.css" integrity="sha384-Gn5384xqQ1aoWXA+058RXPxPg6fy4IWvTNh0E263XmFcJlSAwiGgFAW/dAiS6JXm" crossorigin="anonymous">
</head>
```

### [Bootstrap Template](https://getbootstrap.com/docs/4.0/components/navbar/#how-it-works)