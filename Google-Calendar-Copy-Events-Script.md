# Google Calendar Event Duplicator

This guide shows how to use Google Apps Script to easily duplicate all events from one day to another while preserving colors, descriptions, locations, and guest lists.

## What This Script Does

- Copies all events from a source date to a target date
- Preserves event details including:
  - Title
  - Time (adjusted to the new date)
  - Description
  - Location
  - Color
  - Guests

## How to Use

1. Go to [[script.google.com](https://script.google.com/)](https://script.google.com/)
2. Click "New project"
3. Delete any default code and paste the code below
4. Update the `sourceDate` and `targetDate` variables with your desired dates
5. Click the "Save" icon (or press Ctrl+S) and give your project a name (e.g., "Calendar Duplicator")
6. Click the "Run" button (►) at the top
7. When prompted, authorize the script to access your Google Calendar

## The Code

```javascript
function duplicateEvents() {
  // CUSTOMIZE THESE DATES
  // Source date to copy from (Year, Month-1, Day) - Note: Month is 0-indexed (0=Jan, 1=Feb, 2=Mar, etc.)
  const sourceDate = new Date(2025, 2, 19); // March 19, 2025
  
  // Target date to copy to
  const targetDate = new Date(2025, 2, 20); // March 20, 2025
  
  // Get events from source date (midnight to midnight)
  const startTime = new Date(sourceDate);
  startTime.setHours(0, 0, 0, 0);
  
  const endTime = new Date(sourceDate);
  endTime.setHours(23, 59, 59, 999);
  
  // Get your calendar
  const calendar = CalendarApp.getDefaultCalendar();
  const events = calendar.getEvents(startTime, endTime);
  
  console.log(`Found ${events.length} events on ${sourceDate.toDateString()}`);
  
  // Calculate days difference between source and target date
  const dayDiff = Math.round((targetDate - sourceDate) / (1000 * 60 * 60 * 24));
  console.log(`Copying events with a ${dayDiff} day difference`);
  
  // Duplicate each event to the target date
  events.forEach(event => {
    // Calculate new times based on the actual day difference
    const newStartTime = new Date(event.getStartTime().getTime() + (dayDiff * 24 * 60 * 60 * 1000));
    const newEndTime = new Date(event.getEndTime().getTime() + (dayDiff * 24 * 60 * 60 * 1000));
    
    // Create the new event with basic details
    const newEvent = calendar.createEvent(
      event.getTitle(),
      newStartTime,
      newEndTime,
      {
        description: event.getDescription(),
        location: event.getLocation()
      }
    );
    
    // Copy the color
    const eventColor = event.getColor();
    if (eventColor) {
      newEvent.setColor(eventColor);
    }
    
    // Copy guests if any
    try {
      const guests = event.getGuestList();
      if (guests && guests.length > 0) {
        guests.forEach(guest => {
          newEvent.addGuest(guest.getEmail());
        });
      }
    } catch (e) {
      console.log("Could not copy guests: " + e);
    }
    
    console.log(`Duplicated event: ${event.getTitle()}`);
  });
  
  console.log(`Finished duplicating ${events.length} events to ${targetDate.toDateString()}`);
}
```

## Advanced Usage

### Copying to Multiple Dates

To copy to multiple dates, you can modify the script to use an array of target dates:

```javascript
function duplicateToMultipleDates() {
  // Source date to copy from
  const sourceDate = new Date(2025, 2, 19); // March 19, 2025
  
  // Array of target dates
  const targetDates = [
    new Date(2025, 2, 20), // March 20, 2025
    new Date(2025, 2, 21), // March 21, 2025
    new Date(2025, 3, 2),  // April 2, 2025
    // Add more dates as needed
  ];
  
  // Get events from source date
  const startTime = new Date(sourceDate);
  startTime.setHours(0, 0, 0, 0);
  
  const endTime = new Date(sourceDate);
  endTime.setHours(23, 59, 59, 999);
  
  const calendar = CalendarApp.getDefaultCalendar();
  const events = calendar.getEvents(startTime, endTime);
  
  console.log(`Found ${events.length} events on ${sourceDate.toDateString()}`);
  
  // Process each target date
  targetDates.forEach(targetDate => {
    const dayDiff = Math.round((targetDate - sourceDate) / (1000 * 60 * 60 * 24));
    
    // Duplicate events to this target date
    events.forEach(event => {
      const newStartTime = new Date(event.getStartTime().getTime() + (dayDiff * 24 * 60 * 60 * 1000));
      const newEndTime = new Date(event.getEndTime().getTime() + (dayDiff * 24 * 60 * 60 * 1000));
      
      const newEvent = calendar.createEvent(
        event.getTitle(),
        newStartTime,
        newEndTime,
        {
          description: event.getDescription(),
          location: event.getLocation()
        }
      );
      
      // Copy the color
      const eventColor = event.getColor();
      if (eventColor) {
        newEvent.setColor(eventColor);
      }
      
      // Copy guests if any
      try {
        const guests = event.getGuestList();
        if (guests && guests.length > 0) {
          guests.forEach(guest => {
            newEvent.addGuest(guest.getEmail());
          });
        }
      } catch (e) {
        console.log("Could not copy guests: " + e);
      }
    });
    
    console.log(`Duplicated events to ${targetDate.toDateString()}`);
  });
}
```

### Using a Different Calendar

If you want to use a calendar other than your default one, replace this line:

```javascript
const calendar = CalendarApp.getDefaultCalendar();
```

With one of these options:

```javascript
// Option 1: Get calendar by name
const calendar = CalendarApp.getCalendarsByName('Calendar Name')[0];

// Option 2: Get calendar by ID
const calendar = CalendarApp.getCalendarById('calendar_id@group.calendar.google.com');
```

## Troubleshooting

- **Authorization Issues**: If you get an error about "This app isn't verified," click "Advanced" and then "Go to [Project Name] (unsafe)" to proceed.
- **Execution Issues**: View the execution log by clicking "View > Logs" in the menu.
- **Quota Limits**: Google Apps Script has usage limits. If you're copying many events, you might hit these limits. Consider adding a short delay between operations.

## Notes

- The script does not copy event recurrence settings. Each copied event will be a single instance.
- All-day events are preserved as all-day events.
- The script requires appropriate Calendar permissions to run.