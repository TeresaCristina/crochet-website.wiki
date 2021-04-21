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

### Using [Popper](https://popper.js.org/):

```
npm install popper.js --save
```

Add to angular.json:

```
"scripts": [
            (...)
           "./node_modules/jquery/dist/jquery.min.js"
           ]
```

### [Bootstrap Template](https://getbootstrap.com/docs/4.0/components/navbar/#how-it-works)