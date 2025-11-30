Creating the heading element using ReactDOM
    const elementProps = {className: "greetings", children: "Hello World!"};
    const elementType = "h1";
    const element = React.createElement(elementType, elementProps);
    ReactDOM.render(element, document.getElementById("root"));

Creating the heading element using JSX syntax
 