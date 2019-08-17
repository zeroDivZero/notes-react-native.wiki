Each file creates and exports 1 component.

## Part 1
Import libs needed to create component.
```
import React from 'react';
import { Text, StyleSheet } from 'react-native';
```
`react` lib knows how components work together. `react-native` knows how to take info from those components to show content on device.

## Part 2
Create component - func that returns some **JSX**.
```
const MyComponent = () => {
    return <Text>This is my component.</Text>
};
```

## Part 3
Create stylesheet to style component.
```
const styles = StyleSheet.create({
    textStyle: {
        fontSize: 30
    }
});
```

Apply:

`...<Text style={styles.textStyle}>...`

## Part 4
Export component to be used in project.

`export default MyComponent;`

## Part 5 (Outside Component File)
To use component in another part of project, import:

`import MyComponent from './src/screens/my-component';`
