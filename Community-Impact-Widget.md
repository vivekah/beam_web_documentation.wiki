This widget shows the community impact made by the logged in user or chain with the most recent on top. This impact info will show the community impact made for the whole chain. This widget can show all nonprofits or one.

### Constructor options: 
* [base widget options]
* ThemeConfig 
  * backgroundColor: "#fff",
  * borderRadius: "10px",
  * titleTextTransform: "none",
  * hideBorders: false,
  * hideTabs: false,
  * percentageTextColor: "orange",
  * showLink: true,
  * linkTextFontSize: "small",
  * underlineLink: true

### Render method argument (args):
**Optional argument:**
* nonprofit (int) - The ID of the nonprofit to view impact information 

## Example Script
    
    <script src="https://[domain]/static/core/js/widgets.js"></script>
    <script>
           let widget = new beamApps.CommunityImpactWidget({
               fontFamily: "inherit",
               widgetId: "3e58b83d075e486eb3980cfa27d6bce5",
           });
           let nonprofit = document.getElementById("selected-nonprofit");
           widget.render({nonprofit});
    </script>

## Example Community Impact
* [Sample Site](https://store.sdk.beamimpact.com/community/)
* [Sunscoop](https://sunscoop.com/pages/about)
* [18 East](https://18east.co/pages/about)
