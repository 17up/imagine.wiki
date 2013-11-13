MongoDB Admin [genghis](https://github.com/bobthecow/genghis)

[koding VPS](https://koding.com)

### Google Analytics Api

[google api](https://developers.google.com/analytics/devguides/reporting/core/v3/reference#quota)

[Garb](https://github.com/Sija/garb)

```
gem 'garb', :git => 'git://github.com/Sija/garb.git'

class Exits
  extend Garb::Model

  metrics :exits, :pageviews
  dimensions :city
end

Garb::Session.api_key = "AIzaSyDrx8B0GDF3Nvg4skDM82MlV0bRm8rwQtc"
Garb::Session.login("xxxx","xxxx")
profile = Garb::Management::Profile.all.detect {|p| p.web_property_id == 'UA-45522621-2'}
Exits.results(profile, :filters => {:page_path.eql => '/'})
```