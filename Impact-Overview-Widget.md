This widget should be embedded at the end of a successful checkout flow. This widget shows customers the direct impact of their purchase. It contains 2 progress bars tracking customer’s progress towards (a) a personal goal (e.g., funding 20 seedlings for a local urban farm), and (b) a community goal (e.g., funding 1,000 pounds of produce for local families)


## Constructor options: 
* [base widget options]
* **communityImpactUrl** (string) - This is the URL for the community impact page on the brand site.
* **themeConfig** (from base widget options with additional params):
  * hidePersonalImpactLink (bool): This hides personal impact link when set to true. Defaults to false.
  * hideCommunityImpactLink (bool): This hides community impact link when set to true. Defaults to false.
  * hideTabs (bool): This hides the default tabs in community impact when true (recommended).
  * headerTextFontSize (string): This is the font size of the header text. Defaults to small.
  * linkTextFontSize (string): This is the font size of the impact links (for both personal and community). Defaults to small.  * * * 
  * communityHeaderText (string): This is the header text for the community impact. Defaults to The <chain_name> Community’s Impact:.
  * personalHeaderText (string): This is the header text for the personal impact. Defaults to Your Impact:
  * communityLinkText (string): This is the text for the community impact link. Defaults to See all the impact by <chain_name> community.
  * tileBorderRadius (string): This is the corner radius for the tiles
  * tileCardHeight (int): This is the height of the personal and community tiles

## Render method arguments:
### Required argument:
* user (string) - The Beam-specific ID of a user or email of customer
### Optional argument:
* nonprofit (int) - The ID of the nonprofit the user selected to view impact information

## Available Themes
* default-impact-overview
* minimal-ui-impact-overview
* modern-ui-impact-overview

## Example Script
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

## Example Screenshots
**Minimal UI**
![Minimal UI Screenshot](https://beam-documentation-screenshots.s3-us-west-2.amazonaws.com/Screen+Shot+2020-10-08+at+4.33.58+PM.png)
**Default UI with customizations**
![Default UI with customizations screenshot](https://beam-documentation-screenshots.s3-us-west-2.amazonaws.com/Screenshot+2020-10-21+at+9.06.14+PM.png)
![Default UI with customizations screenshot 2](https://beam-documentation-screenshots.s3-us-west-2.amazonaws.com/Screen+Shot+2021-04-13+at+10.26.14+AM.png)
**Default UI**
![Default UI Impact OverView Screenshot](https://beam-documentation-screenshots.s3-us-west-2.amazonaws.com/Screen+Shot+2020-10-27+at+2.53.32+PM.png)