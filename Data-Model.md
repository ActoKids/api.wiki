# "event":
* "event_id": "string - this is the event id"
* **"user_name"**: "string - this is the name of the user that is entering the event"
* **"event_name"**: "string - this is the short-name for the event, e.g., Fun with Yoga, Soccer, Art Walk"
* "event_link": "string - this is the website for the event(s)"
* "activity_type": "enum string - this is an activity type, event title, based on activity filter including:
Outdoors & Nature, Music, Art, Museum, Sports, Zoo, Camp, Other for this event"
* **"description"**: "string - this is a long description of the event being held"
* **"org_name"**: "string - this is the organization name holding the event"
* "location_name": "string - this is the name of the location where the event is being held"
* **"location_address"**: "string - this is the street address, city, state & zip for the event being held"
* "contact_name": "string - this is the contact name for the event"
* "contact_phone": "string - this is the event contact's phone number"
* "contact_email": "string - this is the event contact's email address"
* **"start_date_time"**: "datetime - event date and start time"
* "end_date_time": "datetime - event date and end time"
* "frequency": "enum string - one time versus recurring (weekly, monthly, etc)"
* **"cost"**: "number - this is the cost of the event"
* "picture_url": "string - this is the url for the image displayed with the event information"
* "min_age": "number - this is the minimum age of the event participant"
* "max_age": "number - this is the maximum age of the event participant"
* "disability_types": "array string - this is a list of the disability types based on the filters including:
Cognitive, Sensory, Vision, Mobility, Hearing, Wheelchair bathrooms, adaptive equipment, etc
targeted-available for this event"
* "inclusive_event": "boolean - if the event is inclusive or not"
* "event_status": "enum string - pending, approved, cancelled, deleted"
* "approver": "string - this is the name of the admin that approved the event"
* "created_timestamp": "datetime - this is the date/time stamp from when an event record was created"

## Parameters in **bold** above are required by the API for POST