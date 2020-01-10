# CRUD USING HOOKS
## Our Components

***
### Dashboard Components:
 * This is where the parent data lives and it renders other components too_

### Form Component
* This is where the form data lives_

### EventList Component:
* This is a component the parent component will pass the data to and this will pass it to it's child component

### EventListItem component
* This component will render by EventList Component and this component takes individual object data to render so in case we want to render a function that takes a single object as argument this is the right place to fire the function

# Dashboard Components
```js
/** @format */

const eventsDashboard = [
  {
    id: "1",
    title: "Trip to Tower of London",
    date: "2018-03-27",
    category: "culture",
    description:
      "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Phasellus sollicitudin ligula eu leo tincidunt, quis scelerisque magna dapibus. Sed eget ipsum vel arcu vehicula ullamcorper.",
    city: "London, UK",
    venue: "Tower of London, St Katharine's & Wapping, London",
    hostedBy: "Bob",
    hostPhotoURL: "https://randomuser.me/api/portraits/men/20.jpg",
    attendees: [
      {
        id: "a",
        name: "Bob",
        photoURL: "https://randomuser.me/api/portraits/men/20.jpg"
      },
      {
        id: "b",
        name: "Tom",
        photoURL: "https://randomuser.me/api/portraits/men/22.jpg"
      }
    ]
  },
  {
    id: "2",
    title: "Trip to Punch and Judy Pub",
    date: "2018-03-28",
    category: "drinks",
    description:
      "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Phasellus sollicitudin ligula eu leo tincidunt, quis scelerisque magna dapibus. Sed eget ipsum vel arcu vehicula ullamcorper.",
    city: "London, UK",
    venue: "Punch & Judy, Henrietta Street, London, UK",
    hostedBy: "Tom",
    hostPhotoURL: "https://randomuser.me/api/portraits/men/22.jpg",
    attendees: [
      {
        id: "b",
        name: "Tom",
        photoURL: "https://randomuser.me/api/portraits/men/22.jpg"
      },
      {
        id: "a",
        name: "Bob",
        photoURL: "https://randomuser.me/api/portraits/men/20.jpg"
      }
    ]
  }
];

class EventDashboard extends Component {
  state = {
    events: eventsDashboard,
    isOpen: false,
    selectedEvent: null
  };

  handleFormOpen = () => {
    this.setState({
      selectedEvent: null,
      isOpen: true
    });
  };

  handleCancel() {
    this.setState({
      isOpen: false
    });
  }

  handleCreateEvent = (newEvent) => {
    newEvent.id = cuid();
    newEvent.hostPhotoURL = "/assets/user.png";
    const updatedEvents = [...this.state.events, newEvent];
    this.setState({
      events: updatedEvents,
      isOpen: false
    });
  };

  handleUpdateEvent = (updatedEvent) => {
    this.setState({
      events: this.state.events.map((event) => {
        if (event.id === updatedEvent.id) {
          return Object.assign({}, updatedEvent);
        } else {
          return event;
        }
      }),
      isOpen: false,
      selectedEvent: null
    });
  };

  handleOpenEvent = (eventToOpen) => () => {
    this.setState({
      selectedEvent: eventToOpen,
      isOpen: true
    });
  };

  handleDeleteEvent = (eventId) => () => {
    const updatedEvents = this.state.events.filter((e) => e.id !== eventId);
    this.setState({
      events: updatedEvents
    });
  };

  render() {
    const { selectedEvent } = this.state;
    return (
      <Grid>
        <Grid.Column width={10}>
          <EventList
            deleteEvent={this.handleDeleteEvent}
            onEventOpen={this.handleOpenEvent}
            events={this.state.events}
          />
        </Grid.Column>
        <Grid.Column width={6}>
          <Button
            onClick={this.handleFormOpen}
            positive
            content="Create Event"
          />
          {this.state.isOpen && (
            <EventForm
              updateEvent={this.handleUpdateEvent}
              selectedEvent={selectedEvent}
              createEvent={this.handleCreateEvent}
              handleCancel={this.handleCancel}
            />
          )}
        </Grid.Column>
      </Grid>
    );
  }
}

export default EventDashboard;


```

# EventForm Component

```js

import React, { Component } from 'react';
import { Form, Segment, Button } from 'semantic-ui-react';

const emptyEvent = {
  title: '',
  date: '',
  city: '',
  venue: '',
  hostedBy: ''
}

class EventForm extends Component {
  state = {
    event: emptyEvent
  };

  componentDidMount() {
    if (this.props.selectedEvent !== null) {
      this.setState({
        event: this.props.selectedEvent
      })
    }
  }

  componentWillReceiveProps(nextProps) {
    if (nextProps.selectedEvent !== this.props.selectedEvent) {
      this.setState({
        event: nextProps.selectedEvent || emptyEvent
      })
    }
  }

  onFormSubmit = evt => {
    evt.preventDefault();
    if (this.state.event.id) {
      this.props.updateEvent(this.state.event);
    } else {
      this.props.createEvent(this.state.event);
    }
  };

  onInputChange = (evt) => {
      const newEvent = this.state.event;
      newEvent[evt.target.name] = evt.target.value
      this.setState({
          event: newEvent
      })
  }

  render() {
    const { handleCancel } = this.props;
    const { event } = this.state;
    return (
      <Segment>
        <Form onSubmit={this.onFormSubmit}>
          <Form.Field>
            <label>Event Title</label>
            <input name='title' onChange={this.onInputChange} value={event.title} placeholder="Event Title" />
          </Form.Field>
          <Form.Field>
            <label>Event Date</label>
            <input name='date' onChange={this.onInputChange} value={event.date}  type="date" placeholder="Event Date" />
          </Form.Field>
          <Form.Field>
            <label>City</label>
            <input name='city' onChange={this.onInputChange} value={event.city}  placeholder="City event is taking place" />
          </Form.Field>
          <Form.Field>
            <label>Venue</label>
            <input name='venue' onChange={this.onInputChange} value={event.venue}  placeholder="Enter the Venue of the event" />
          </Form.Field>
          <Form.Field>
            <label>Hosted By</label>
            <input name='hostedBy' onChange={this.onInputChange} value={event.hostedBy}  placeholder="Enter the name of person hosting" />
          </Form.Field>
          <Button positive type="submit">
            Submit
          </Button>
          <Button onClick={handleCancel} type="button">
            Cancel
          </Button>
        </Form>
      </Segment>
    );
  }
}

export default EventForm;

```

# EventLists Component

```js
  
import React, { Component } from 'react'
import EventListItem from './EventListItem'

class EventList extends Component {
  render() {
    const {events, onEventOpen, deleteEvent} = this.props;
    return (
      <div>
        <h1>Event List</h1>
        {events.map((event) => (
        <EventListItem deleteEvent={deleteEvent} onEventOpen={onEventOpen} key={event.id} event={event}/>
        ))}
      </div>
    )
  }
}

export default EventList

```

# EventListItem

```js
import React, { Component } from 'react';
import { Segment, Item, Icon, List, Button } from 'semantic-ui-react';
import EventListAttendee from './EventListAttendee'

class EventListItem extends Component {
  render() {
    const {event, onEventOpen, deleteEvent} = this.props;
    return (
      <Segment.Group>
        <Segment>
          <Item.Group>
            <Item>
              <Item.Image size="tiny" circular src={event.hostPhotoURL}/>
              <Item.Content>
                <Item.Header as="a">{event.title}</Item.Header>
                <Item.Description>
                  Hosted by <a>{event.hostedBy}</a>
                </Item.Description>
              </Item.Content>
            </Item>
          </Item.Group>
        </Segment>
        <Segment>
          <span>
            <Icon name="clock" /> {event.date} |
            <Icon name="marker" /> {event.venue}
          </span>
        </Segment>
        <Segment secondary>
          <List horizontal>
          {event.attendees && event.attendees.map((attendee) => (
            <EventListAttendee key={attendee.id} attendee={attendee}/>
          ))}

          </List>
        </Segment>
        <Segment clearing>
        <span>{event.description}</span>
          <Button onClick={deleteEvent(event.id)} color="red" floated="right" content="Delete" />
          <Button onClick={onEventOpen(event)} color="teal" floated="right" content="View" />
        </Segment>
      </Segment.Group>
    );
  }
}

export default EventListItem;

```

# UPDATING DATA EXPLAIN

1. Create your parent/actual data 
2. Create a sub-state and that state is what it will represent a single data and that data is when a user clicks on view more for example

1 . We will create two functions thus one function will take a data from the parent and we use lifecycle method to update the form state whenever a user clicks on edit button

2.  Next we will create another function a function to update the data whenever a user clicks on submit in this case the function that will update our form state will run first to update our form state before this functions 

The updateFunction will take an argument which is from a form and update the state so before that we have to loop through the original data and check if the current data id thus the data in our parent state is equal to the form data id which is the data we sent from the parent to update the state, if they are equal then we will update that particular event

```js
 handleUpdateEvent = (updatedEventFromForm) => {
    this.setState((prevEvents) => ({
      events: prevEvents.map((event) => {
        if (event.id === updatedEventFromForm.id) {
          return { ...updatedEventFromForm };
        } else {
          return event;
        }
      }),
      isOpen: false,
      selectedEventData: null
    }));
  };

```


3. Our main target is to take a dynamic data from parent data and pass it to the form component state and use component lifecycle to update the form state and in the form field we can populate their values using ```value = {title.value}```



# Method 1

```js
/** @format */

import React, { useState } from "react";

const AddUserForm = (props) => {
  //InitialState
  const initialFormState = {
    id: null,
    name: "",
    username: ""
  };

  const [user, setUser] = useState(initialFormState);

  const handleInputChange = (event) => {
    const { name, value } = event.target;
    setUser({ ...user, [name]: value });
  };

  return (
    <form
      onSubmit={(event) => {
        event.preventDefault();
        if (!user.name || !user.username) return;

        props.addUser(user);
        setUser(initialFormState);
      }}
    >
      <label>Name</label>
      <input
        type="text"
        name="name"
        value={user.name}
        onChange={handleInputChange}
      />
      <label>Username</label>
      <input
        type="text"
        name="username"
        value={user.username}
        onChange={handleInputChange}
      />
      <button>Add new user</button>
    </form>
  );
};

export default AddUserForm;

```
```js
import React, { useState } from "react";

function App() {

  const [fullName, setfullName] = useState({
    fName: '',
    lName: ''
  });



  const handleFormSubmit = (e) => {
    e.preventDefault();
    console.log(fullName)

  }

  const handleInputChange = (e) => {

    const { name, value } = e.target

    //Never use event in setState so we have to destructure it and grab the name and the value

    //javascript treate variable names in object as strings but in our case we want to update the name in the target so we will

    setfullName((preValue) => {
      return {
        ...preValue,
        [name]: value
      }
    })


  }


  return (
    <div className="container">
      <h1>Hello {fullName.fName} - {fullName.lName} </h1>
      <form onSubmit={handleFormSubmit}>
        <input name="fName" placeholder="First Name" value={fullName.fName} onChange={handleInputChange} />
        <input name="lName" placeholder="Last Name" value={fullName.lName} onChange={handleInputChange} />
        <button type='submit'>Submit</button>
      </form>
    </div>
  );
}

export default App;


```
