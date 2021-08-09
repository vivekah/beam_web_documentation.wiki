## To integrate Beamwidget:
1. Beam generates a widget ID with the chain's API Key. This will serve as the [base widget options] widgetId value
2. Add Beamwidget JavaScript file to the target page bottom using the HTML script tag and add a second HTML script tag to program Beamwidgets. Initialize & call render method on widget to show widget.

## To initialize a widget
All Beam widget classes are accessible through global variable window.beamApps. To initialize a Beamwidget, you need to provide some options to the constructor. 
### Required options:
* **widgetId** (string)- The widget ID for retrieving the data for rendering the widget.
* **themeConfig** (object) - This is an object containing widget theming data.

### Base widget options
* containerId (string) - The id of div that will contain widget. Defaults to "beam-widget-container"
* textColor (string) - Hex color code of widget texts. Defaults to "#737373"
* loadingScreenContent (string) - The content to show during widget rendering. Content can be a text or an HTML content. Defaults to "Please wait..."
* forceMobileView (bool): This will force the mobile version of the widget. Default is false
* themeConfig (object) - This is an object containing widget theming data.
  * id (string) - The theme ID. This influences the way UI elements are displayed. Possible values are; **default-nonprofit**, **lunchbox-nonprofit**, **default-impact-overview**, **luchbox-impact-overview**
  * textColor (string): Hex color code of widget texts. Defaults to "#737373"
  * fontFamily: (string) - The font family to use for all widget texts. If a different value either than the default is provided, that font should be installed. Defaults to "poppins"
  * gradientColors: List of hex color codes for rendering widget gradient outline. The last hex color code in the list is used as the default theme color. Defaults to ["#F7CE68", "#FF944B"]
  * progressBarColors (array of stop color objects): This changes the colors shown for the progress bar. Default to the value:  

            [
             {color: "#85bcd7", offset: "0%"},
             {color: "#fbeb63", offset: "50%"},
             {color: "#ff944b", offset: "100%"},
            ]
  * headerBeamLogoMargin: This changes the margin from the line of the beam logo
  * headerPartnerLogoMargin: This changes the margins of our partner's logo

## Widgets
* [Nonprofit Widget](https://github.com/vivekah/beam_web_documentation/wiki/Nonprofit-Widget)
* [Impact Overview Widget](https://github.com/vivekah/beam_web_documentation/wiki/Impact-Overview-Widget)
* [Community Impact Widget](https://github.com/vivekah/beam_web_documentation/wiki/Community-Impact-Widget)
* [Aggregate Community Impact Widget](https://github.com/vivekah/beam_web_documentation/wiki/Community-Aggregate-Widget)

