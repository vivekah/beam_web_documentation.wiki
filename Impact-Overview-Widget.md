This widget should be embedded at the end of a successful checkout flow. This widget shows the last personal impact made by the user and a recent community impact made by a chain globally or specific to a non profit if a nonprofit value is specified.

## Constructor options: 
* [base widget options]
* **communityImpactUrl** (string) - This is the URL for the community impact page on the brand site.
* **themeConfig** (from base widget options with additional params):
  * hidePersonalImpactLink (bool): This hides personal impact link when set to true. Defaults to false.
  * hideCommunityImpactLink (bool): This hides community impact link when set to true. Defaults to false.
  * headerTextFontSize (string): This is the font size of the header text. Defaults to small.
  * linkTextFontSize (string): This is the font size of the impact links (for both personal and community). Defaults to small.  * * * 
  * communityHeaderText (string): This is the header text for the community impact. Defaults to The <chain_name> Community’s Impact:.
  * personalHeaderText (string): This is the header text for the personal impact. Defaults to Your Impact:
  * communityLinkText (string): This is the text for the community impact link. Defaults to See all the impact by <chain_name> community.
  * personalLinkText (string): This is the text for the personal impact link. Defaults to Learn more about <chain_name>.
  
## Render method arguments:
### Required argument:
* user (string) - The Beam-specific ID of a user or email of customer
### Optional argument:
* nonprofit (int) - The ID of the nonprofit the user selected to view impact information

## Available Themes
* default-impact-overview
* minimal-ui-impact-overview

## Example
    <script src="https://[domain]/static/core/js/widgets.js"></script>
    <script>
           let widget = new beamApps.ImpactOverviewWidget({
               fontFamily: "inherit",
               widget: "3e58b83d075e486eb3980cfa27d6bce5",
               themeConfig: {
                  id: "minimal-ui-impact-overview",
                  fontFamily: "poppins",
                  textColor: "#333",
                  gradientColors: ["#F7CE68", "#FF944B"],
                  tileBorderRadius: "0",
                  hideCommunityImpactLink: true
                }
           });
           let user = document.getElementById("logged-in-user");
           let nonprofit = document.getElementById("selected-nonprofit");
           if (user) {
             widget.render(user, nonprofit);
           }
    </script>

