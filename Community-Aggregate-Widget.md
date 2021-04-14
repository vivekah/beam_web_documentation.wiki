Often embedded in pages like "About Us," or "Our Mission," the community aggregate widget provides a summary view of all customers' completion of progress towards the community goals for each nonprofit the brand supports. 

### Constructor options: 
* [base widget options]
* ThemeConfig 
  * headerDesktopFontSize: "39px",
  * borderRadius: "10px",
  * headerText: "What We've Funded",
  * subHeaderText: "Here’s the impact that our community has made so far in partnership with Beam. Our impact is growing every day—scroll to check out the goals we’re working towards together right now.",
  * sectionImageUrl: "https://d1jhb45gnbgj0c.cloudfront.net/chains/img/shalom-de-leon-gyIfTI85bbQ-unsplash.jpg",


### Render method argument (args):
**Optional argument:**
* nonprofit (int) - The ID of the nonprofit to view impact information 

## Example Script
    
    <script src="https://[domain]/static/core/js/widgets.js"></script>
<script type="text/javascript">
    let widget = new beamApps.CommunityImpactAggregateWidget({
        containerId: 'beam-community-aggregate-widget-container',
        widgetId: '{{ beam_widget_id }}',
        themeConfig: {
            fontFamily: '"Helvetica Neue", sans-serif',
            textColor: "#000",
            headerDesktopFontSize: "39px",
            gradientColors: ["#F7CE68"],
            progressBarColors: [
                { color: "rgb(120, 143, 106)", offset: "100%" }
            ],
            headerText: "What we've funded",
            subHeaderText: "Here’s the impact that our community has made so far in partnership with Beam. Our impact is growing every day—scroll to check out the goals we’re working towards together right now.",
            sectionImageUrl: "https://d1jhb45gnbgj0c.cloudfront.net/chains/img/shalom-de-leon-gyIfTI85bbQ-unsplash.jpg"
        }
    });
      widget.render().then(()=>{
    	$.fn.isVisible = function () {
    		let elementTop = $(this).offset().top;
    		let elementBottom = elementTop + $(this).outerHeight();

    		let viewportTop = $(window).scrollTop();
		    let viewportBottom = viewportTop + $(window).height();

    		return elementBottom > viewportTop && elementTop < viewportBottom;
		};
  		$('.stepUpCounter').data("visible", false)
    	$(window).on('DOMContentLoaded load resize scroll', function(){
          $('.stepUpCounter').each(function(evt){
          //validate if element is in view
          if ($(this).isVisible() && !$(this).data('visible')){
              $(this).data('visible', true)
            beamApps.CommunityImpactAggregateWidget.prototype.animateValue(this, $(this).data('start'), $(this).data('end'), 5000)
          }
        })
    	});
    });

</script>

## Example Aggregate Impact
* [Frankie](https://frankiecollective.com/pages/social-impact-1)

