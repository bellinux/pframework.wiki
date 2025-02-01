
- [Getting Started](#getting-started)
- [Communication between Devices](#communication-between-devices)
- [Available components](#available-components)
- [Example usage](#example-usage)

---

Welcome to the documentation for [**Protobject Framework**], designed to build physical, distributed and advanced interactive systems. Protobject Framework allows you to use HTML5, CSS and JavaScript to program your applications, enabling flexibility and power in creating interactive components. These components can be programmed across different devices, facilitating complex and distributed system development.

## Getting Started

To include Protobject Framework you have to put the following code below <body> tag in any HTML page:

```html
<script src="https://app.protobject.com/framework/p.js"></script>
<script src="config.js"></script>
```

The config.js let developers configure the main page, and secondary pages. The main page show a plus icon (+) on the right side to let secondary pages connect to the main page.

An example of config.js is the following:

```javascript
Protobject.initialize([
  { 
    name: "Button",
    page: "button.html",
  },
  { 
    name: "Lamp",
    page: "index.html",
    main: true, //index.html is the main page and show (+) icon
  }
]);

 

```

## Communication between Devices

Each project in Protobject Code consists of multiple source files, each corresponding to a different device (smartphone, tablet, PC). These source files can have either `.js` or `.py` extensions, depending on the language used. This allows for the use of both JavaScript and Python within the same project. For example, a `.js` file on one device will use JavaScript, while a `.py` file on another device will use Python.

Devices can send and receive messages from each other using the [Protobject Communication API](Protobject-Communication-API). This facilitates seamless communication and interaction between different components of your interactive application.

## Available components
Components are displayed in the right sidebar.