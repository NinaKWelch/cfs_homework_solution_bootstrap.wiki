# Step by step guide to Homework Solution with Bootstrap.

## Linking Bootstrap to your project

1. Add a link to Bootstrap to the `head` element of each HTML page before any other stylesheets

2. Add a link to Font Awesome icons to the `head` element of each HTML page

```
<head>
  //...
  <!-- Bootstrap -->
  <link
    rel="stylesheet"
    href="https://stackpath.bootstrapcdn.com/bootstrap/4.4.1/css/bootstrap.min.css"
    integrity="sha384-Vkoo8x4CGsO3+Hhxv8T/Q5PaXtkKtu6ug5TOeNV6gBiFeWPGFN9MuhOf23Q9Ifjh"
    crossorigin="anonymous"
  >
  <!-- Font Awesome Icons -->
  <link
    rel="stylesheet"
    href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.13.0/css/all.min.css"
    crossorigin="anonymous"
  >
  <link rel="stylesheet" href="./css/main.css">
</head>
```

3.  Add Bootstrap related scripts right before the closing `body` tag in this order:

```
<body>
  //...
  <script
      src="https://code.jquery.com/jquery-3.4.1.slim.min.js"
      integrity="sha384-J6qa4849blE2+poT4WnyKhv5vZF5SrPo0iEjwBvKU7imGFAV0wwj1yYfoRSJoZ+n"
      crossorigin="anonymous"
  >
  </script>
  <script
      src="https://cdn.jsdelivr.net/npm/popper.js@1.16.0/dist/umd/popper.min.js"
      integrity="sha384-Q6E9RHvbIyZFJoft+2mJbHaEWldlvI9IOYy5n3zV9zzTtmI3UksdQRVvoxMfooAo"
      crossorigin="anonymous"
  >
  </script>
  <script
      src="https://stackpath.bootstrapcdn.com/bootstrap/4.4.1/js/bootstrap.min.js"
      integrity="sha384-wfSDF2E50Y2D1uUdj0O3uMBJnjuUD4Ih7YwaYd1iqfktj0Uod8GCExl3Og8ifwB6"
      crossorigin="anonymous"
  >
  </script>
</body>
```

These scripts are required for some of the Bootstrap's inbuilt functionality like menu toggle buttons, carousel  slides, modals and scroll behaviour.

## Containers 

Bootstrap uses a [flexbox grid](https://getbootstrap.com/docs/4.5/layout/grid/) for responsive layouts. In order to use the grid, the parent element has to be wrapped in a [container](https://getbootstrap.com/docs/4.5/layout/overview/) class.

1. Add a class of `container-fluid` to `header` and `footer` elements in _index.html_

This creates a container that is as wide as the viewport.

```
<body>
  <header class="container-fluid">
    //...
  </header>

  //...

  <!-- Footer -->
  <footer class="container-fluid">
    //...
  </footer>
  //...
</body>
```



## Flex

Use flex classes to [enable flex behaviours](https://getbootstrap.com/docs/4.5/utilities/flex/#enable-flex-behaviors)

1. Add classes of `d-md-flex justify-content-between align-items-center align-self-center` to `section` element in _index.html_

By using the class `d-md-flex` the flexbox alignment will apply only to screens that are 768px or wider

2. Change the order of fimages with `order-md-` class

```
<section id="gallery" class="image-gallery d-md-flex justify-content-around align-items-center align-self-center">
  <img src="./img/pic1.jpeg" class="order-md-1" alt="whaleshark">
  <img src="./img/pic2.jpeg" class="order-md-3" alt="badger">
  <img src="./img/pic3.jpeg" class="order-md-2" alt="cow">
</section>
```

Because the images are 

## Background and text colours

Use [color classes](https://getbootstrap.com/docs/4.5/utilities/colors/) to change background and text colour.

1. Add classes of `bg-dark` and `text-white` to the `footer` element in _index.html_

```
<footer class="container-fluid bg-dark-text-white">
  //...
</footer>
```

## Jumbotron

Use [jumbotron component](https://getbootstrap.com/docs/4.5/components/jumbotron/) for creating hero displays

1. Add the following classes to the hero section in _index.html_

```
<!-- Jumbotron -->
<div class="jumbotron jumbotron-fluid">
  <div class="container text-center">
     <h2 class="display-4">Welcome to my first HTML page!</h2>
     <p class="lead">
          Lorem ipsum dolor sit amet consectetur, adipisicing elit. Veniam labore ullam hic doloremque est debitis
          temporibus tenetur nisi quibusdam nesciunt quo, eligendi quos error libero minus quod. Autem, sunt unde.
     </p>
     <button onclick="buttonAlert()" type="button" class="btn btn-primary btn-lg">Click me!</button>
  </div>
</div><!-- end of Jumbotron -->
``` 

## Responsive images

For [responsive images](https://getbootstrap.com/docs/4.5/content/images/), use the `img-fluid` class.

1. Add a class of `img-fluid` to the images in _index.html_

```
<section id="gallery">
  <img src="./img/pic1.jpeg" class="img-fluid" alt="whaleshark">
  <img src="./img/pic2.jpeg" class="img-fluid" alt="badger">
  <img src="./img/pic3.jpeg" class="img-fluid" alt="cow">
</section>
```
