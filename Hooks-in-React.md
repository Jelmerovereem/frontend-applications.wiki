Een React Hook laat je gebruik maken van React functies en features.

![](https://i.morioh.com/2934a8d84c.png)  
[Bron](https://morioh.com/p/3671d1232dc6)

### useState
In de `useState()` Hook kan je een waarde aanmaken die je kan updaten door middel van een event handler etc.  
Voorbeeld:
```js
function states() {
  const [leeftijd, setLeeftijd] = useState(42);
  const [fruit, setFruit] = useState('banaan');
  const [todos, setTodos] = useState([{ text: 'Leer React Hooks' }]);
}
```

### useEffect
`useEffect()` voert code/functies uit die niet tijdens het renderen moeten gebeuren want die zouden andere componenten kunnen aantasten. Deze code/functies noemen we "side _effects_".  
React voert elke `useEffect()` uit na elke render.  
Voorbeeld:
```js
useEffect(() => {
  document.title = `Je hebt ${count} keer geklikt`;
})
```

### Regels
Voer Hooks alleen uit "at the top level". En voer geen Hooks uit in loops, conditions of nested functions.  
Voer alleen Hooks uit van React function components. Geen Hooks uitvoeren vanuit normale JavaScript functies.

### Bronnen
* [https://reactjs.org/docs/hooks-overview.html](https://reactjs.org/docs/hooks-overview.html)