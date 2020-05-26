# Step by step guide to completing Module 2 homework with Bootstrap

## Linking Bootstrap to your project

1. Add a link to Bootstrap styles to the `head` element of each HTML page **before** any other stylesheets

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

[jQuery](https://jquery.com/) is a JavaScript library designed to simplify HTML DOM manipulation and event handling. More about Bootstrap and JavaScript [here](https://getbootstrap.com/docs/4.2/getting-started/javascript/).

## Background and text

To change background and text colour, use [color classes](https://getbootstrap.com/docs/4.5/utilities/colors/).

To align text, use [text alignment classes](https://getbootstrap.com/docs/4.5/utilities/text/).

1. Add classes of `bg-dark text-white` to the `footer` element

2. Add a class of `text-center` to the `p` element in the footer

```
<footer class="bg-dark text-white">
  //...
  <p class="text-center">
    Made with <span class="heart">&hearts;</span> by Code First Girls &copy; 2019
  </p>
</footer>
```

## Breakpoints for mobile first responsive design

Bootstrap uses media queries for responsive layouts. There are four [breakpoints](https://getbootstrap.com/docs/4.5/layout/overview/) and a default layout, all with their own classes. 

- the default classes apply to any screen size
- **sm** classes apply to screens between 576px and 767px
- **md** classes apply to screens between 768px and 991px
- **lg** classes apply to screens between 992px and 1199px
- **xl** classes apply to screens that are 1200px or wider

## Margins and padding

To add spacing, use [margin and padding classes](https://getbootstrap.com/docs/4.5/utilities/spacing/). Bootstrap uses [rem units](https://www.w3schools.com/cssref/css_units.asp).

- Use `m-` class together with one of the six options (`0`, `1`, `2`, `3`, `4` and `5`) to add the same top, right, bottom and left margin to all screen sizes: `<div class="m-3"></div>`

- Use `my-` with one of the six options for the same top and bottom margin: `<div class="my-1"></div>`

- Use `mx-` with one of the six options for the same right and left margin: `<div class="mx-2"></div>`

- Use `mx-auto` to center **block level elements with a set width** horizontally: `<div class="mx-auto"></div>`

- Use `mt-` for top margin, `mr-` for right margin, `mb-` for bottom margin and `ml-` for left margin: `<div class="mt-3 mr-2 mb-4 ml-1"></div>`

- Use `m-`, `my-`, `mx-`, `mt-`, `mr-`, `mb-` or `ml-` together with `sm-`, `md-`, `lg-` or `xl-` to add different size margin at various breakpoints: `<div class="m-sm-1 m-md-2 m-lg-3 m-xl-4"></div>`

Same applies to padding, just use `p` instead of `m`.

1. Add classes of `pt-4 pb-2` to the `footer` element

2. Add a class of `mb-3` to the parent `div` element for the social links

3. Add a class of `mr-3` next to the first social link (Facebook)

```
<footer class="pt-4 pb-2 bg-dark text-white">
  <div class="mb-3">
    <a
      href="https://www.facebook.com"
      target="_blank
      class="social-link mr-3"
      aria-label="Facebook"
    >
       <i class="fab fa-facebook-f"></i>
    </a>
    //...
  </div>
  //...
</footer>
```

4. Add a class of `my-md-5` next to the `image-gallery` class

```
<section id="gallery" class="image-gallery my-md-5">
   //...
</section>
```

## Flexbox grid

To [enable flex behaviours](https://getbootstrap.com/docs/4.5/utilities/flex/#enable-flex-behaviors), use `d-flex` classes. More about Bootstrap flexbox grid [here](https://getbootstrap.com/docs/4.5/layout/grid/).

1. Add classes of `d-flex justify-content-center` to the parent `div` element for the social links

2. Add classes of `d-inline-flex justify-content-center align-items-center` next to the `social-link` class

```
<div class="mb-2 d-flex justify-content-center">
  <a
     href="https://www.facebook.com"
     target="_blank"
     class="social-link mr-3 d-inline-flex justify-content-center align-items-center"
     aria-label="Facebook"
  >
     <i class="fab fa-facebook-f"></i>
  </a>
  <a
    href="https://www.instagram.com"
    target="_blank"
    class="social-link d-inline-flex justify-content-center align-items-center"
    aria-label="Instagram"
  >
    <i class="fab fa-instagram"></i>
  </a>
</div>  
```

You can specify at which breakpoint the flex grid will be applied. For example, if you want the flex layout to take effect at screens larger than 768px, use the `d-md-flex` class.

3. Add classes of `d-md-flex justify-content-around align-items-center` next to the `image-gallery` class

4. Change the order of images on screens larger than 768px with `order-md-` class

```
<section id="gallery" class="image-gallery my-5 d-md-flex justify-content-around align-items-center">
  <img src="./img/pic1.jpeg" class="order-md-1" alt="whaleshark">
  <img src="./img/pic2.jpeg" class="order-md-3" alt="badger">
  <img src="./img/pic3.jpeg" class="order-md-2" alt="cow">
</section>
```

## Buttons

You can style buttons with the [button component](https://getbootstrap.com/docs/4.5/components/buttons/).

1. Add classes of `btn btn-lg btn-primary` to the `button` element

```
<button type="button" onclick="buttonAlert()" class="btn btn-lg btn-primary">
  Click me!
</button>
```

## Jumbotron

You can create hero displays with the [jumbotron component](https://getbootstrap.com/docs/4.5/components/jumbotron/).

1. Add classes of `jumbotron jumbotron-fluid mb-0` next to the `hero` class in _index.html_

The `mb-0` removes the default margin form the `jumbotron` class.

2. Add classes of `container text-center` to the inner `div`

3. Add a class of `display-4` to the `h2` element

4. Add a class of `lead` to the `p` element

```
<!-- Jumbotron -->
<div class="hero jumbotron jumbotron-fluid mb-0">
  <div class="container text-center">
     <h2 class="display-4">Welcome to my first HTML page!</h2>
     <p class="lead">
          Lorem ipsum dolor sit amet consectetur, adipisicing elit. Veniam labore ullam hic doloremque est debitis
          temporibus tenetur nisi quibusdam nesciunt quo, eligendi quos error libero minus quod. Autem, sunt unde.
     </p>
     //...
  </div>
</div><!-- end of Jumbotron -->
```

## Navingation

You can create a top navigation bar with the [navbar component](https://getbootstrap.com/docs/4.5/components/navbar/).

To make the navbar fixed to the top of the viewport, use the `fixed-top` class. If you do so, remember to **add padding** to the top of the main content as the fixed position takes the navbar out of the normal flow of the DOM.

```
<!-- Nav -->
<nav class="navbar navbar-expand-md fixed-top navbar-light bg-light border-bottom">
  //...
</nav>

<!-- Main -->
<main class="pt-5">
  //...
</main>
```

***

Your homepage should look like this:

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,h_570/v1590145134/homework_solution_bootstrap_1_qganyc.png) ![](https://res.cloudinary.com/ninaw/image/upload/c_scale,h_570/v1590323488/homework_solution_bootstrap_2_whyioz.png)
***

# Page 2

1. Copy the `footer` element from _index.html_ to _page2.html_

2. Copy the `nav` element from _index.html_ to _page2.html_, but remember to change the links

3. Add padding top to the main content

```
<!-- Nav -->
<nav class="navbar navbar-expand-md fixed-top navbar-light bg-light border-bottom">
  <a class="pb-0 navbar-brand text-uppercase" href="../index.html">
    <h1>Homework</h1>
  </a>
  //...
  <div class="collapse navbar-collapse" id="mainNavigation">
    <ul class="navbar-nav ml-auto">
      <li class="nav-item">
        <a class="nav-link" href="../index.html">Home</a>
      </li>
      //...
    </ul>
  </div>
</nav>

<!-- Main -->
<main class="pt-5">
   //...
</main>
```

## Jumbotron

1. Add classes of `jumbotron jumbotron-fluid mb-0` next to the `hero hero-image` classes

2. Add classes of `container ml-0 px-4 text-white` to the inner `div`

3. Add a class of `display-4` to the `h2` element

4. Add a class of `lead` to the `p` element

```
<div class="hero hero-image jumbotron jumbotron-fluid">
  <div class="container ml-0 px-4 text-white">
     <h2 class="display-4">Welcome to Page 2!</h2>
     <p class="lead">
       Lorem ipsum dolor sit amet consectetur adipisicing elit. Enim nemo dolor consequatur fugit voluptatem facilis
       saepe iure debitis distinctio cum libero atque laborum perferendis, officia quo quod eum, velit corrupti.
     </p>
  </div>
</div>
```

## Default grid

In order to use Bootstrap's [default grid](https://getbootstrap.com/docs/4.5/layout/grid/), the parent element has to be wrapped in a [container](https://getbootstrap.com/docs/4.5/layout/overview/).

Here is an example of a basic grid:

```
<div class="container">
  <div class="row">
    <div class="col">
      //...
    </div>

    <div class="col">
      //...
    </div>

    <div class="col">
      //...
    </div>
  </div>
</div>
```

The grid has **12 equal width columns** and each child element of the parent element with a class of `row` can span across all 12 columns or as many columns as you would like it to. You control this with the `col` class.

- an element with a class of `col` will be divided into equal sized columns based on how many child elements there are within the parent element. In the above example, the width of each child would be 1/3 of the width of the parent element

- an element with a class of `col-12` will be as wide as the parent element

- an element with a class of `col-6` will be half the width of the parent element

- two child elements inside a parent element with a class of `col-6` will be displayed side by side in two columns

- three elements inside a parent element with a class of `col-4` will be displayed side by side in three columns

The width of a child element with classes of `col-12 col-sm-6 col-md-4 col-lg-3` will be:

- the same width as the parent element for screens 575px and smaller
- half of the width of the parent element for screens between 576px and 767px (sm)
- 1/3 of the width of the parent element for screens between 768px and 991px (md)
- 1/4 of the width of the parent element for screens larger (or equal) than 992px (lg) 

1. Add a class of `container` to the parent `div` element for the sections in _page2.html_

Now, the content within the `container` class has a **max-width** at each responsive breakpoint. If you want the content to be as wide as the viewport use `container-fluid` instead.

2. Add a class of `row no-gutters justify-content-around mb-4` next to the `media-gallery` class

`no-gutters` will remove default margin and padding form the grid. 

3. Add classes of `row justify-content-center mb-4` to the `section` element with an `id` of `poll`

4. Add classes of `col-11 col-sm-9 col-md-7 col-lg-5` to the inner `div` of the poll section

```
<div class="container">
  <section id="media" class="media-gallery row no-gutters justify-content-around mb-4">
    //...
  </section><!-- end of media -->

  <section id="poll" class="row justify-content-center mb-4">
    <div class="col-11 col-sm-9 col-md-7 col-lg-5">
      //...
    </div>
  </section><!-- end of poll -->
<div>
```

## Media Gallery

You can use [figure component](https://getbootstrap.com/docs/4.5/content/figures/) for the `figure` element.

1. Add class of `figure` to the `figure` elements

2. Add classes of `figure-caption text-center` to the `figcaption` elements

```
<figure class="figure">
  //...
    <figcaption class="figure-caption text-center">
      Whale Shark documentary form BBC
    </figcaption>
</figure>
  
<figure class="figure">
  //...
    <figcaption class="figure-caption text-center">
      Construction toy demo
    </figcaption>
</figure>
```

## Table

Use [table component](https://getbootstrap.com/docs/4.5/content/tables/) for `table` elements.

1. Add classes of `table table-bordered table-striped` to the `table` element

```
<table class="table table-bordered table-striped">
  //...
</table>
```

## Responsive images

Use `img-fluid` class for [responsive images](https://getbootstrap.com/docs/4.5/content/images/) that scale with the size of the viewport as and when needed. 

```
<img src="..." class="img-fluid" alt="Responsive image">
```

***

Your page should look like this:

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,h_570/v1590288664/homework_solution_bootstrap_3.html_foqhl9.png) ![](https://res.cloudinary.com/ninaw/image/upload/c_scale,h_570/v1590288680/homework_solution_bootstrap_4_moo6nj.png)

***

# Customisation

You may want to change some of the Bootstrap default styling and the easiest way to do it is to assign a new value to the property you want to change. You can do this in your custom css file.

Always add the link to your custom css file **after** the link to Bootstrap in the head of your document. This way the custom styles are applied last.

Use Chrome Dev Tools to check which css class selector has the property you want to change and then reassign it. 

For example, if you want to change the primary background colour, assign a new value to the `background-color` property of the `bg-primary` class selector:

```
.bg-primary {
  background-color: red;
}
```

In this case, using the default `bg-primary` class in the HTML will result in a red background instead of the default blue.

If you want to change a button colour, remember to change the colour of the hover and active states as well. Chrome Dev Tools has an option to view these by clicking on the **:hov** option at the top of the style tab and selecting those states.

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_700/v1590288671/devtools_3_rkxc9e.png)

***

# All done!

## Demo

https://ninakwelch.github.io/homework_solution_bootstrap/

## Links

- [completed index.html](https://github.com/NinaKWelch/homework_solution_bootstrap/blob/master/index.html)
- [completed page2.html](https://github.com/NinaKWelch/homework_solution_bootstrap/blob/master/pages/page2.html)
- [completed main.css](https://github.com/NinaKWelch/homework_solution_bootstrap/blob/master/css/main.css)


