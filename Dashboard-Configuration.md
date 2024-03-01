# Dashboard Configuration

The actual dashboard configuration is loaded in the ui-lovelace.yaml file. This causes the standard dashboard to be overwritten with the customized dashboard.

This is achieved by the line

```yaml
!include lovelace/index.yaml
```

The YAML files for the dashboard are located in the "lovelace" folder.

## Structure

In order to achieve a better overview and maintainability, the YAML files have been split up.

- `components/`
contains individual components such as the sidebar and the wallpanel

- `pages/`
contains the separated pages like overview, livingroom, kitchen etc.

- `styles/`
contains the card_mod styles for single card configurations

- `index.yaml`
loads all nesessary configuration files