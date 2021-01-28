Mijn React componenten zijn de _tooltip_, _titel_, _legenda_, _svg/visualisatie container_ en de _bronnen_.
```jsx
<Tooltip />
<VisTitle text={visTitleText} />
<Legend />
<SvgContainer width={1200} height={600} />
<Sources />
```

Hier laat ik 2 verschillende manieren zien op hoe ik componenten kon gebruiken en heb gebruikt:  
**Manier 1:**
```jsx
// App.js
import { Tooltip } from "./components/tooltip.js";
<Tooltip />

// ./components/tooltip.js
export const Tooltip = () => {
  return (<div className="tooltip"></div>)
}
```
**Manier 2:**
```jsx
// App.js
import VisTitle from "./components/visTitle.js";
<VisTitle text={visTitleText} />

// ./components/visTitle.js
export default function VisTitle({text}) {
  return (
     <h1>{text}</h1>
  )
}
```