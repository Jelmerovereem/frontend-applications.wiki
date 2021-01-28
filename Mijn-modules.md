## Modules
In React kan je dus stukken code goed isoleren om veel overzicht en structuur te houden.  
Ik heb dit gedaan door middel van mijn losse stukken code op te verdelen in **modules**.  
Zie [hier mijn modules](https://github.com/Jelmerovereem/frontend-applications/tree/main/src/modules).

Eigenlijk zijn dit losse functions die ik dan import en export door alle bestanden heen.

Voorbeeld:
```jsx
// App.js
import addCoordinates from "./modules/addCoordinates.js";
garageLocatieData = addCoordinates(garageLocatieData);

// ./modules/addCoordinates.js
export default function addCoordinates(garageLocatieData) {
	// from Stan Brankras  https://github.com/StanBankras/functional-programming/blob/56585a9b63601b68de3bcc3b26050b85ca05cf5e/utils.js#L36-L54
	function replaceOccurences(string, replace, replaceBy) {
	    return string.split(replace).join(replaceBy);
	}

	function replaceMultipleOccurences(string, replaceArray, replaceBy) {
	    let replaceString = string;
	    replaceArray.forEach((r) => replaceString = replaceOccurences(replaceString, r, replaceBy));
	    return replaceString;
	}

	function getCenterCoord(coordinates) {

	    const type = coordinates.split(' ')[0];
	    let longLat = replaceMultipleOccurences(coordinates, [type + ' (', '(', ')', ','], '').split(' ');
	    if (type === 'POINT') {
	        longLat = [Number(longLat[0]), Number(longLat[1])];
	    } else {
	        let latTotal = 0;
	        let longTotal = 0;

	        longLat.forEach((x, index) => {
	            if (index === 0 || index % 2 === 0) return longTotal += Number(x);
	            return latTotal += Number(x);
	        });

	        longLat = [longTotal / (longLat.length / 2), latTotal / (longLat.length / 2)];
	    }

	    return longLat;


	}

	let coordinatesArray = [];
	garageLocatieData.forEach((garage) => {
		let coordinateObj;
		if (garage.areageometryastext !== "" && garage.areageometryastext !== undefined) {
			if (!Number.isNaN(getCenterCoord(garage.areageometryastext)[0]) || !Number.isNaN(getCenterCoord(garage.areageometryastext)[1])) {
			coordinateObj = {
				areaId: garage.areaid,
				long: getCenterCoord(garage.areageometryastext)[0],
				lat: getCenterCoord(garage.areageometryastext)[1]
			}
			coordinatesArray.push(coordinateObj)
		}
		}
	})

	return coordinatesArray;
}
```