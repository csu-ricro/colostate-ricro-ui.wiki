[Go to top]: #

# Library Components
Library components are exported when published to NPM and are accessible to other packages that they are imported to.

## App
**`1.1.1`**
App is the main entry point for the template. This contains the Redux provider and Material-UI (MUI) theme wrappers. It also contains the wrapper that holds the CSU branded header and footer. Recommended to be the top-level component and used within index.js.

| Prop             | Type   | Required  | Description  |
|------------------|:------:|:---------:|--------------|
| config           | object | ✓        | Config is imported from config.json. See [[Configuration]] for required and optional values. |
| reducers         | func   | 🗙        | This will allow for adding custom reducers to the Redux provider |
| reduxMiddleware  | func   | 🗙        | Customize the Redux Middleware options. Must be set to beable to view the Redux store in Redux Dev Tools. |
| theme            | object | 🗙        | Override the default theme. See [[Configuration]] for required object chains |
| header           | node   | 🗙        | Overrides the default header with another Node object |
| noGutters        | bool   | 🗙        | Removes all padding from mainContent |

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
[Go to top]
***

## Dashboard
**`1.1.1`**
Dashboard is a wrapper for the [MUI Card](https://material-ui-next.com/demos/cards/) component that is branded to CSU.

| Prop             | Type   | Required  | Description  |
|------------------|:------:|:---------:|--------------|
| classes          | object | ✓        | Required styling for the component. Handled by withStyles from MUI within the class. |
| title            | string | ✓        | Title of the dashboard. |
| cardActions      | node   | 🗙        | Card Actions to append to the bottom of the card. See [MUI Card](https://material-ui-next.com/demos/cards/) for examples. |
| alignCARight     | bool   | 🗙        | Align the Card Actions to the right of the container. Default: `false` |

### Example
```jsx
import React, {Component} from 'react';
import {Dashboard} from 'ricro-app-template';

class DashboardEx extends Component {
  render() {
    const actions = [
      <Button onClick={this.onDialogClose} color="primary" key={0}>
        Disagree
      </Button>,
      <Button onClick={this.onDialogClose} color="primary" raised key={1}>
        Agree
      </Button>,
    ];

    return (
      <Dashboard title='Example Dashboard' cardActions={actions}>
        ...
      </Dashboard>
    );
  }
}
```
[Go to top]
***

## Dialog
**`1.2.0`**
Dialog is a wrapper for the [MUI Dialog](https://material-ui-next.com/demos/dialogs/) component that is branded to CSU.

| Prop             | Type   | Required  | Description  |
|------------------|:------:|:---------:|--------------|
| classes          | object | ✓        | Required styling for the component. Handled by `withStyles()` from MUI within the class. |
| fullScreen       | bool   | ✓        | Required fullscreening the component on a mobile device. Handled by `withMobileDialog()` from MUI within the class. |
| onRequestClose   | func   | ✓        | Function passthrough for [MUI Dialog](https://material-ui-next.com/demos/dialog/) to close the dialog when a close request is sent |
| title            | string | 🗙        | Title of the dialog |
| open             | node   | 🗙        | Specifies if the Dialog should be open onload. Default: `false` |
| dialogActions    | node   | 🗙        | Dialog Actions for [MUI Dialog](https://material-ui-next.com/demos/dialogs/) |
| dialogProps      | object | 🗙        | Add additional [MUI Dialog](https://material-ui-next.com/demos/dialogs/) props |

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
    return (
      <div>
        <ListItem button onClick={this.handleOpenClick}>
          <ListItemIcon>
            <Icon>account_circle</Icon>
          </ListItemIcon>
          <ListItemText inset primary='Account Settings' />
        </ListItem>
        <Dialog
          title='Account Settings'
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
[Go to top]
***

## LoadMore :construction:
LoadMore is a horizontal loading bar that takes advantage of [MUI's LinearProgress](https://material-ui-next.com/demos/progress/#linear). This is currently in development.

[Go to top]
***

## Login
**`1.1.1`**
Login is an extension of the [MUI List](https://material-ui-next.com/demos/lists/) component that will trigger a login event and prompt the user to login into CSU's Shibboleth if they're not already. It also allows the user to view their account information and logout of the app. Note: to completely logout of Shibboleth the user must completely close their browser session. This component leverages Redux. The `/redux/Login` version is exported in the NPM package instead of just the raw component so that it can access teh Redux store.

| Prop             | Type   | Required  | Description  |
|------------------|:------:|:---------:|--------------|
| classes          | object | ✓        | Required styling for the component. Handled by `withStyles` from MUI within the class. |
| api              | object | ✓        | API object containing auth location and API location |
| autoLogin        | bool   | 🗙        | Automatically prompt the user to login to Shibboleth if they aren't. This will redirect them to the Shibboleth login if no Shibboleth session exists |
| user             | object | 🗙        | User object retrieved from the API. |
| height           | string | 🗙        | Overrides the height of the container the Login component. The string must match the expression _/^[0-9]+(em&#124;ex&#124;ch&#124;rem&#124;vw&#124;vh&#124;vmin&#124;vmax&#124;%&#124;cm&#124;mm&#124;in&#124;px&#124;pt&#124;pc)$/g_. Default: `null` |

### Example
```jsx
import React, {Component} from 'react';
import {Login} from 'ricro-app-template';

class LoginEx extends Component {
  render() {
    return (
      <Login height='64px'/>
    );
  }
}
```
[Go to top]
***

## Snackbar
**`1.2.0`**
Snackbar is an extension of the [MUI Snackbar](https://material-ui-next.com/demos/snackbars/) component. This component is essentially wrapper with some quick customizations.

| Prop             | Type   | Required  | Description  |
|------------------|:------:|:---------:|--------------|
| classes          | object | ✓        | Required styling for the component. Handled by `withStyles` from MUI within the class. |
| state            | object | ✓        | State object of the Snackbar passed from the parent. Must have non-null keys `open` and `transition` |
| children         | string | ✓        | Message to be displayed in the snackbar |
| onRequestClose   | func   | ✓        | Function passthrough for [MUI Snackbar](https://material-ui-next.com/demos/snackbars/) to close the snackbar when a close request is sent |
| type             | oneOf  | 🗙        | `['default', 'error', 'success', 'info', 'warning']` Controls the default look and feel of the snackbar for some common message types |
| snackbarProps    | object | 🗙        | Add additional [MUI Snackbar](https://material-ui-next.com/demos/snackbars/) props |
| noIcon           | bool   | 🗙        | Disable the icon for type classes |

### Example
```jsx
import React, {Component} from 'react';
import ReactDOM from 'react-dom';
import Button from 'material-ui/Button';
import App, {Snackbar, slideTransition} from 'ricro-app-template';
import config from './config.json';

class SnackbarTest extends Component {
  state = {
    snackbar: {
      open: false,
      transition: null,
    }
  };

  handleClick = (transition, slideProps = {}) => () => {
    this.setState({
      snackbar: {
        open: true,
        transition: transition.bind(this, slideProps),
      }
    });
  };

  updateState = (key, value) => {
    this.setState({
      [key]: value,
    });
  }

  render() {
    return (
      <App config={config}>
        <Button
          onClick={this.handleClick(slideTransition,{direction:'right'})}
          raised
          >
          Open Snackbar
        </Button>
          <Snackbar
            state={this.state.snackbar}
            type={'success'}
            onRequestClose={this.updateState.bind(this, 'snackbar',{...this.state.snackbar,open:false})}
            snackbarProps={{
              autoHideDuration: 5e3,
              anchorOrigin: {
                vertical: 'top',
                horizontal: 'left',
              }
            }}
            >
            This is a snackbar with the type: success
          </Snackbar>
      </App>
    );
  }
}
```
[Go to top]
***

## UserAccountSettings
**`1.1.1`**
UserAccountSettings is a custom [Dialog](#dialog) for the user to view their account information such as their CSU ID, eID, and their associated roles. It activated by a [MUI ListItem](https://material-ui-next.com/api/list-item/).

| Prop        | Type   | Required | Description  |
|-------------|:------:|:--------:|--------------|
| classes     | object | ✓       | Required styling for the component. Handled by withStyles from MUI within the class. |
| user        | object | ✓       | User object obtained from the API. Exact key-value pairs can be found in [[Configuration]]. |
| dialogProps | object | 🗙       | Prop passthrough for customizing the internal [Dialog](#dialog) |

### Example
```jsx
import React, {Component} from 'react';
import Menu from 'material-ui/Menu';
import {UserAccountSettings} from 'ricro-app-template';

class AccountEx extends Component {
  state = {
    menuOpen: false,
    menuAnchor: null,
  }
  handleRequestClose = () => {
    this.setState({menuOpen: false,});
  };
  render() {
    return (
      <Menu
        id='account-menu'
        anchorEl={this.state.menuAnchor}
        open={this.state.menuOpen}
        onRequestClose={this.handleRequestClose}
        >
        <UserAccountSettings user={this.props.user}/>
      </Menu>
    );
  }
}
```
[Go to top]
***

## UserAccountSettings
**`1.2.1`**
UserAccountSettings lets the user view what roles they have and what information the system has about them.

| Prop             | Type   | Required  | Description  |
|------------------|:------:|:---------:|--------------|
| classes          | object | ✓        | Required styling for the component. Handled by withStyles from MUI within the class. |
| user             | object | ✓        | User object obtained from the API. Exact key-value pairs can be found in [[Configuration]]. |
| dialogProps      | node   | 🗙        | Passthrough for props to dialog props. |

### Example
```jsx
import React from 'react';
import ReactDOM from 'react-dom';
import UAS from './UserAccountSettings';

const testUser = {
  eId: "dlennox",
  csuId: 830126214,
  hrId: 254611,
  ariesId: 11397072,
  displayName: "Daniel Lennox",
  firstName: "Daniel",
  lastName: "Lennox",
  nickname: "Daniel",
  email: "daniel.lennox@colostate.edu",
  loginTime: "2017-10-15T23:55:53.105Z",
};

const div = document.createElement('div');
ReactDOM.render(<UAS user={testUser}/>, div);
```
[Go to top]
***

# Core Components
Core components are not exported when published to NPM but are required for some of the library components.
## AppTemplate
## Footer
## Header
## CsuSvgUnitLogo