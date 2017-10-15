# Library Components
Library components are exported when published to NPM and are accessible to other packages that they are imported to.

## App
App is the main entry point for the template. This contains the Redux provider and Material-UI (MUI) theme wrappers. It also contains the wrapper that holds the CSU branded header and footer. Recommended to be the top-level component and used within index.js.

| Prop             | Type   | Required  | Description  |
|------------------|:------:|:---------:|--------------|
| config           | object | ✓        | Config is imported from config.json. See [[Configuration]] for required and optional values. |
| reducers         | func   | 🗙        | This will allow for adding custom reducers to the Redux provider |
| reduxMiddleware  | func   | 🗙        | Customize the Redux Middleware options |
| theme            | object | 🗙        | Override the default theme. See [[Configuration]] for required object chains |

### Example
```jsx
import App from 'ricro-app-template';
import config from './config.json';

<App
   config={config}
   reduxMiddleware={window.__REDUX_DEVTOOLS_EXTENSION__ && window.__REDUX_DEVTOOLS_EXTENSION__()}
   >
   ...
</App>
```

## Dashboard
Dashboard is a wrapper for the [MUI Card](https://material-ui-next.com/demos/cards/) component that is branded to CSU.

| Prop             | Type   | Required  | Description  |
|------------------|:------:|:---------:|--------------|
| classes          | object | ✓        | Required styling for the component. Handled by withStyles from MUI within the class. |
| title            | string | ✓        | Title of the dashboard. |
| cardActions      | node   | ✕        | Card Actions to append to the bottom of the card. See [MUI Card](https://material-ui-next.com/demos/cards/) for examples. |
| alignCARight     | bool   | 🗙        | Align the Card Actions to the right of the container. Default: _false_ |

### Example
```jsx
import {Dashboard} from 'ricro-app-template';

<Dashboard title='Example Dashboard'>
   ...
</Dashboard>
```

## Dialog
## Snackbar
## LoadMore
## Login
## UserAccountSettings

# Core Components
Core components are not exported when published to NPM but are required for some of the library components.
## AppTemplate
## Footer
## Header
## CsuSvgUnitLogo