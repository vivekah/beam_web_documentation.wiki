This widget should be embedded at the end of a successful checkout flow. This widget shows customers the direct impact of their purchase. It contains 2 progress bars tracking illustrating how the customers’ purchase helped them progress towards (a) a personal goal (e.g., funding 20 seedlings for a local urban farm), and (b) a community goal with all customers (e.g., funding 1,000 pounds of produce for local families). Below the personal progress bar,  there is a link allowing customers to learn more about the nonprofit they’ve supported, which often opens the nonprofit’s website in a new tab. Below the community progress bar, there is a link to navigate to the Community Impact Widget.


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
               widget: widgetID,
               themeConfig: {
                  id: "minimal-ui-impact-overview",
                  fontFamily: "poppins",
                  textColor: "#333",
                  progressBarColors: [
                      { color: "#5ed1ba", offset: "100%" },
                  ],                  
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
**Modern UI**
![Modern UI Screenshot](https://beam-documentation-screenshots.s3.us-west-2.amazonaws.com/Screen+Shot+2021-07-07+at+1.02.39+PM.png)
**Minimal UI**
![Minimal UI Screenshot](https://beam-documentation-screenshots.s3-us-west-2.amazonaws.com/Screen+Shot+2020-10-08+at+4.33.58+PM.png)
**Default UI with customizations**
![Default UI with customizations screenshot](https://beam-documentation-screenshots.s3-us-west-2.amazonaws.com/Screenshot+2020-10-21+at+9.06.14+PM.png)
![Default UI with customizations screenshot 2](https://beam-documentation-screenshots.s3-us-west-2.amazonaws.com/Screen+Shot+2021-04-13+at+10.26.14+AM.png)