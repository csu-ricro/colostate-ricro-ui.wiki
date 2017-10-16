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
import React from 'react';
import ReactDOM from 'react-dom';
import registerServiceWorker from './registerServiceWorker';
import App from 'ricro-app-template';
import config from './config.json';

ReactDOM.render(
  <App config={config} reduxMiddleware={window.__REDUX_DEVTOOLS_EXTENSION__ && window.__REDUX_DEVTOOLS_EXTENSION__()}>
    ...
  </App>,
  document.getElementById('root')
);

registerServiceWorker();
```

## Dashboard
Dashboard is a wrapper for the [MUI Card](https://material-ui-next.com/demos/cards/) component that is branded to CSU.

| Prop             | Type   | Required  | Description  |
|------------------|:------:|:---------:|--------------|
| classes          | object | ✓        | Required styling for the component. Handled by withStyles from MUI within the class. |
| title            | string | ✓        | Title of the dashboard. |
| cardActions      | node   | 🗙        | Card Actions to append to the bottom of the card. See [MUI Card](https://material-ui-next.com/demos/cards/) for examples. |
| alignCARight     | bool   | 🗙        | Align the Card Actions to the right of the container. Default: _false_ |

### Example
```jsx
import React, {Component} from 'react';
import {Dashboard} from 'ricro-app-template';

class DashboardEx extends Component {
  render() {
    return (
      <Dashboard title='Example Dashboard'>
        ...
      </Dashboard>
    );
  }
}
```

## Dialog
Dialog is a wrapper for the [MUI Dialog](https://material-ui-next.com/demos/dialog/) component that is branded to CSU.

| Prop             | Type   | Required  | Description  |
|------------------|:------:|:---------:|--------------|
| classes          | object | ✓        | Required styling for the component. Handled by withStyles from MUI within the class. |
| onRequestClose   | func   | ✓        | Function passthrough for [MUI Dialog](https://material-ui-next.com/demos/dialog/) to close the dialog when a close request is sent |
| open             | node   | 🗙        | Specifies if the Dialog should be open onload. Default _false_ |
| dialogActions    | node   | 🗙        | Dialog Actions for [MUI Dialog](https://material-ui-next.com/demos/dialog/). |

### Example
```jsx
import React, {Component} from 'react';
import {ListItem, ListItemIcon, ListItemText} from 'material-ui/List';
import Icon from 'material-ui/Icon';
import {Dialog} from 'ricro-app-template';

class UserAccount extends Component {
  state = {
    open: true,
  }
  handleRequestClose = () => {
    this.setState({
      open: false,
    });
  }
  handleOpenClick = () => {
    this.setState({
      open: true,
    });
  }
  render() {
    const classes = this.props.classes;
    return (
      <div>
        <ListItem button onClick={this.handleOpenClick}>
          <ListItemIcon>
            <Icon>account_circle</Icon>
          </ListItemIcon>
          <ListItemText inset primary='Account Settings' />
        </ListItem>
        <Dialog
          title="Account Settings"
          onRequestClose={this.handleRequestClose}
          open={this.state.open}
          >
          ...
        </Dialog>
      </div>
    );
  }
}
```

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