Ik gebruik D3.js voor het visualiseren van mijn data en concept.

Ik heb eerst een svg container component aan gemaakt:

```jsx
// App.js
import { SvgContainer } from "./components/svgContainer.js";
<SvgContainer width={1200} height={600} />

// ./components/svgContainer.js
export const SvgContainer = ({chrildren, width, height}) => {
  return (
    <svg width={width} height={height}>
      <g>
      </g>
    </svg>
  )
}
```

[Map toevoegen](https://github.com/Jelmerovereem/frontend-applications/blob/28d3994d2daa159f08c6b9eaf4a3cd2e77138fe0/src/modules/createMap.js#L4)

### Data renderen
Met de `useEffect()` Hook heb ik ervoor gezorgd dat na het renderen de data pas wordt gerenderd.  
Eerst [fetch](https://github.com/Jelmerovereem/frontend-applications/blob/28d3994d2daa159f08c6b9eaf4a3cd2e77138fe0/src/App.js#L38) ik de data, dan voeg ik [coordinaten](https://github.com/Jelmerovereem/frontend-applications/blob/28d3994d2daa159f08c6b9eaf4a3cd2e77138fe0/src/modules/addCoordinates.js#L1) toe aan de garages. Daarna [combineer](https://github.com/Jelmerovereem/frontend-applications/blob/28d3994d2daa159f08c6b9eaf4a3cd2e77138fe0/src/modules/combineData.js#L1) ik de verschillende datasets. Daarna komt de magic met het renderen van de [D3 cirkels](https://github.com/Jelmerovereem/frontend-applications/blob/28d3994d2daa159f08c6b9eaf4a3cd2e77138fe0/src/modules/renderCircles.js#L4) op de map.