# Library Components
Library components are exported when published to NPM and are accessible to other packages that they are imported to.

## App
App is the main entry point for the template. This contains the Redux provider and Material-UI (MUI) theme wrappers. It also contains the wrapper that holds the CSU branded header and footer.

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

## CsuDashboard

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