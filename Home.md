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

1. Add a class of `container-fluid` to `header`, `main` and `footer` elements in _index.html_

This creates a container that is as wide as the viewport.

2. Add a class of `container-lg` to the `section` element in _index.html_

This creates a container that has the maximum width of 960px.

```
<body>
  <header class="container-fluid">
    //...
  </header>

  <!-- Main -->
  <main class="container-fluid">
    //...
    <section id="gallery" class="container-lg">
      //...
    </section>
  </main>

  <!-- Footer -->
  <footer class="container-fluid">
    //...
  </footer>
  //...
</body>
```

## Responsive images

For [responsive images](https://getbootstrap.com/docs/4.5/content/images/), use the `img-fluid` class.

1. Add a class of `img-fluid` to the images in _index.html_

```
<section id="gallery" class="container-lg">
  <img src="./img/pic1.jpeg" class="img-fluid" alt="whaleshark">
  <img src="./img/pic2.jpeg" class="img-fluid" alt="badger">
  <img src="./img/pic3.jpeg" class="img-fluid" alt="cow">
</section>
```

## Background and text colors

Use [color classes](https://getbootstrap.com/docs/4.5/utilities/colors/) to change background and text color.

1. Add classes of `bg-dark` and `text-white` to the `footer` element in _index.html_

```
<footer class="container-fluid bg-dark-text-white">
  //...
</footer>
```

