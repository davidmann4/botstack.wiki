Welcome to the fb-chatbot-framework-rails wiki!


#MODULES

## Web Search Module

```ruby
	search_request_on_website(
	      	url: "http://www.chefkoch.de/",
	      	form_name: 'searchform',
	      	result_css_selector: 'li.search-list-item > a',
	      	image_css_selector: 'img'
	)

		handle_search_result(
			url: "http://www.chefkoch.de",
      		result_css_selector: ".ingredients__container"
    	)

```