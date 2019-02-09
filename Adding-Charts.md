To add a new chart: 

1. Create a widget in the `inst/folder`
   - Document requirements for the widget
   - Is there a way to import widgets from other repos? 
2. Save a shell settings object in `generateSettings()`
3. Update `data/settingsMetadata` 
   - add a column with the widgets name, and mark TRUE/FALSE for settings that apply or not. 
   - add rows for new settings
4. Other stuff needed? Updates to App? 