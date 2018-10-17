## Planned releases

**v0.1.0** - Shell for htmlwidget

**v0.2.0** - Configuration options for htmlwidget

**v0.2.1** - Update dependencies. tweak settings to sync with latest js releases

**v0.3.0** - Helper functions for detecting data standards and generating functions

**v0.4.0** - Shiny shell
  - Navigation between pages. 
  - *simple* Data loading page. 
  - Chart page (using detected standards for loaded data)

**v0.5.0** - Shiny Settings page
  - Reactive page that automatically populates based on settings object provided

## On Deck

- enhanced data standard detection. Option to load non-required options (filters, groups, analysisFlag) by default. 
- automatically subset (and clean?) loaded data to contain only the needed rows/columns
- more complex data loading page (multiple files & data standards)
- add additional charts