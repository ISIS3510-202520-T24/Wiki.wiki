# Value Proposition
Our app, AceUp, is a complete and centralised platform designed by and for university students, solving the everyday frustrations of academic life. Instead of wandering between apps for grades, schedules, and reminders—or constantly asking classmates for their availability—students can manage everything in one place. AceUp combines intuitive design with essential features that actually matter: semester planning, schedule sharing, and up-to-date information on grades and GPAs, all in a simple layout that cuts through clutter. Unlike alternatives that hide their real value behind expensive paywalls, AceUp delivers its core features upfront, making it a truly student-first solution that supports productivity, collaboration, and peace of mind throughout the semester.

Beyond this, AceUp integrates smart features that reduce effort and anticipate student needs, and its collaboration, analytics, and sharing (CAS) features that strengthen connections, support coordination, and provide meaningful insights. Unlike alternatives that hide their real value behind expensive paywalls, AceUp delivers its core features upfront, making it a truly student-first solution that supports productivity, collaboration, and peace of mind throughout the semester.

# UI/UX Design

## Colour Palette
<img align="left" width="488" alt="Colour Palette" src="https://github.com/user-attachments/assets/c3aee8f9-6749-4bad-abbf-ee7e5c50afc4" />

### Rationale
For AceUp principal colours, we settled on a blue-leaning aesthetic derived from a dark blue (HEX #122C4A) and a vibrant aquamarine (HEX #50E3C2). Blue is the colour most often associated with academics and intelligence, hence why we think it's a perfect colour to link to our app. Then comes the slight calmness that comes with the colour green, which is referenced in our app through the aquamarine, without losing the sharpness of the smart blue tone.

Once settled, we expanded the range of those colours:
- **Aquamarine:** We included a slightly brighter tone to use when we define our app's dark mode. It is often advised to manage two sets of slightly different colour palettes so that the dark version of the app can still have enough contrast.
- **Blue:** Knowing the app won't survive with a single blue, we derived four extra shades from the original colour.

As a foundation for these main colours, we also implemented a series of light and dark "neutral" shades. These colours aim to play the roles of off-white and off-black within our scheme, with the "off" factor being that the colours lean slightly towards a yellow-ish/beige-ish tone that gives a papery/academic feeling.

On top of that, we have support colours, which are designed specifically to stand out against our app in order to get the attention of users when needed.

And last but not least, although we haven't yet defined all the exact tones we'll be offering, we will also have a palette of several different colours in more than one shade, from which the users will be able to personalise the display of each of their courses.

<br clear="left"/>  

## Fonts
<img align="left" width="488" alt="Font" src="https://github.com/user-attachments/assets/5ef23467-1e5b-41ae-a76e-d780792f5f67" />

Up until now, we've been working with a princiál font for AceUp: [Inter](https://fonts.google.com/specimen/Inter). We wish to make a visually pleasing app without making it overwhelming for our users. Inter has proven to be stylish without being too distracting or clashing with the colour scheme and styling being used.

We have added an additional font for the app name itself: [Sansita](https://fonts.google.com/specimen/Sansita?query=sansita&preview.text=AceUp)

<br clear="left"/> 


## Icons and Images
### Logos
<img width="400" alt="Dark" src="https://github.com/user-attachments/assets/b9b02e68-64f6-439b-b918-9238f4892266" />
<img width="400" alt="Light" src="https://github.com/user-attachments/assets/2636e022-efe1-4f85-9608-e3b3200515a9" />

This is the logo for our app.


### Icons
The icon set we'll be using comes from Font Awesome and contains essentially every icon we could ever need while developing AceUp. Here is a small sample of the style the icons have:
<img alt="v7-new-icon" src="https://github.com/user-attachments/assets/ccdbc3da-1bbd-4ee0-9b83-c68d589b8dff" />


## UI Prototype
[AceUp Figma Mockup](https://www.figma.com/design/547gkVffenJxPzhHCG8HJi/AceUp-Prototype?node-id=1202-5839&t=SXFmwo2DUYu0eVrH-1)


## Navigational Patterns

### Hamburger Menu
As the main way of navigating our app, we chose to use a hamburger menu. This menu, located at the upper left corner, provides access to all the main screens that our app will have (calendar, week view, today, planner, sharing, settings, teachers, etc.). The burger menu will always be available, with the exception of a few screens where the user edits info or sees details of some specific class/assignment instance.

### Floating Action Button
In some instances of our app, we make use of a "plus" FAB to provide quick access to adding a new class, exam, etc.


## Native Prototype
For each version of our app, we implemented six views: *Login*, *Sign up*, *Today*, *Holidays*, *Shared*, *Group*

To check out the code, please refer to the [Swift](https://github.com/ISIS3510-202520-T24/AceUp-Swift) and [Dart](https://github.com/ISIS3510-202520-T24/AceUp-Flutter) repositories