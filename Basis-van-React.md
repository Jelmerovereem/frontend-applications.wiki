### Aanmaken React App
Om een React app aan te maken run je `npx create-react-app` in je terminal. Deze command creeërt de nodige bestanden en mappen.

![](https://cdn.jsdelivr.net/gh/facebook/create-react-app@27b42ac7efa018f2541153ab30d63180f5fa39e0/screencast.svg)  
_[Bron](https://create-react-app.dev/docs/getting-started/)_

Na het verwijderen van onnodige bestanden en al het _bloed zweet en tranen_ ziet mijn mappen structuur er zo uit:  
![](![image](https://user-images.githubusercontent.com/58043913/106119286-4dc80280-6155-11eb-93c2-4a3165f459c1.png))

**JSX**  
Jsx is een syntax extensie voor JavaScript die wordt aanbevolen om met React te gebruiken.  
JSX maakt gebruik van "React elements", daar kom ik later nog op terug.

**React componenten**  
Een component roep(render) je aan door middel van html syntax: `<Tag />`.  
Componenten zijn afhankelijke stukjes code die je herhalend kan gebruiken, lijkt op normale functies, maar componenten staan echt apart en returnen html code.

Voorbeeld component:
```js
function Message(props) {
  return <h1>Welkom bij de React app, {props.name}</h1>;
}
```
Dit is een simpele manier van een component opstellen door middel van een normale JavaScript functie.

Als je dit component wilt renderen:
```js
const WelcomeMsg = <Message name="Mark0" />;
ReactDOM.render(
  WelcomeMsg,
  document.getElementById('root')
);
```

Je isoleert componenten door middel van de componenten in andere bestanden te zetten met ES6 syntax `import` en `export`.

**PascalCase**  
React syntax maakt gebruik van PascalCase, daarbij is elke 1e letter van een woord een hoofdletter.  
Als je al bekend bent met camelCase, dan is de enige aanpassing dat je de allereerste letter ook met hoofdletter typt.

**Bronnen**  
* [https://reactjs.org/docs/introducing-jsx.html](https://reactjs.org/docs/introducing-jsx.html)
* [https://reactjs.org/docs/components-and-props.html](https://reactjs.org/docs/components-and-props.html)
* [https://reactjs.org/docs/create-a-new-react-app.html](https://reactjs.org/docs/create-a-new-react-app.html)
* [https://techterms.com/definition/pascalcase](https://techterms.com/definition/pascalcase)