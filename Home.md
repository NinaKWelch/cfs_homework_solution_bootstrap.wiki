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

## Background and text

Use [color classes](https://getbootstrap.com/docs/4.5/utilities/colors/) to change background and text colour.

Use [text alignment classes](https://getbootstrap.com/docs/4.5/utilities/text/) for aligning text.

1. Add classes of `bg-dark` and `text-white` to the `footer` element in _index.html_

2. Add class of `text-center` to the `p` element in the footer

```
<footer class="bg-dark text-white">
  //...
  <p class="text-center">Made with <span class="heart">&hearts;</span> by Code First Girls &copy; 2019</p>
</footer>
```

## Responsive breakpoints

Bootstrap uses media queries for [breakpoints](https://getbootstrap.com/docs/4.5/layout/overview/) so that you can create responsive layouts that adjust to different screen sizes. The default layout is for mobile phones that have a width of 575px or smaller.

There are **four** breakpoints that have their own classes and they are small (576px), medium (768px), large (992px) and extra large (1200px). 

## Margins and padding

Use [margin and padding classes](https://getbootstrap.com/docs/4.5/utilities/spacing/) to add responsive spacing to your elements.

- Use `m-` class together with one of the six properties (`0`, `1`, `2`, `3`, `4`, `5` and auto) to add the same top, right, bottom and left margin to all screen sizes: `<div class="m-3"></div>`.

- Use `my-` for the same top and bottom margin: `<div class="my-1"></div>`.

- Use `mx-` for the same right and left margin: `<div class="mx-2"></div>`.

- Use `mt-` for top margin, `mr-` for right margin, `mb-` for bottom margin and `ml-` for left margin: `<div class="mt-3 mr-2 mb-4 ml-1"></div>`

- Use `m-`, `my-`, `mx-`, `mt-`, `mr-`, `mb-` or `ml-` together with `sm-`, `md-`, `lg-` or `xl-` to add different size margin at various breakpoints: `<div class="m-sm-1 m-md-2 m-lg-3 m-xl-4"></div>`

Same applies to padding, just use `p` instead of `m`.

1. Add classes of `py-3 py-md-4` to the `footer` element in _index.html_

2. Add a class of `mb-2` to the `div` element for the social links

3. Add a class of `mr-3` to the first social link (Facebook)

```
<footer class="py-3 py-md-4 bg-dark text-white">
  <div class="mb-2">
    <a href="https://www.facebook.com" class="social-link mr-3" aria-label="Facebook">
       <i class="fab fa-facebook-f"></i>
    </a>
    //...
  </div>
  //...
</footer>
```

4. Add a class of `my-5` to the `section` element in _index.html_

```
<section id="gallery" class="image-gallery my-5">
   //...
</section>
```

## Grid

Bootstrap uses a [flexbox grid](https://getbootstrap.com/docs/4.5/layout/grid/) for changes in the layout. Use `d-flex` classes to [enable flex behaviours](https://getbootstrap.com/docs/4.5/utilities/flex/#enable-flex-behaviors).

You can specify to which breakpoint the flex grid will be applied. For example, if you want the flex layout to take effect at screens larger than 768px, use the `d-md-flex` class.

1. Add classes of `d-flex justify-content-center` to the `div` element for the social links in the footer

2. Add classes of `d-inline-flex justify-content-center align-items-center` to the social links

```
<div class="mb-2 d-flex justify-content-center">
  <a
     href="https://www.facebook.com"
     class="social-link mr-3 d-inline-flex justify-content-center align-items-center"
     aria-label="Facebook"
  >
     <i class="fab fa-facebook-f"></i>
  </a>
  <a
    href="https://www.instagram.com"
    class="social-link d-inline-flex justify-content-center align-items-center"
    aria-label="Instagram"
  >
    <i class="fab fa-instagram"></i>
  </a>
</div>  
```

3. Add classes of `d-md-flex justify-content-around align-items-center` to the `section` element in _index.html_

4. Change the order of images on screens larger than 768px with `order-md-` class

```
<section id="gallery" class=""image-gallery my-5 d-md-flex justify-content-around align-items-centerr">
  <img src="./img/pic1.jpeg" class="order-md-1" alt="whaleshark">
  <img src="./img/pic2.jpeg" class="order-md-3" alt="badger">
  <img src="./img/pic3.jpeg" class="order-md-2" alt="cow">
</section>
```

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

## Containers 

In order to use Bootstrap's default grid system, the parent element has to be wrapped in a [container](https://getbootstrap.com/docs/4.5/layout/overview/) class.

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



