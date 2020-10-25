### Frontend tools
* [layercake.graphics](https://layercake.graphics/)
* [sveltematerialui](https://sveltematerialui.com/demo/card)
* [svelte-materialify](https://svelte-materialify.vercel.app/)
* [Smelte is a UI framework built on top of Svelte and Tailwind CSS using Material Design spec.](https://smelte.netlify.app/)
* [Notus Svelte](https://www.creative-tim.com/learning-lab/tailwind/svelte/alerts/notus?ref=ns-index)
* [madewithsvelte](https://madewithsvelte.com/)

### Functionality
* [healthchecks](https://healthchecks.io/)
* [Pingdom](https://www.pingdom.com/)
* [uptimerobot](https://uptimerobot.com/#features)
* [Apex](https://apex.sh/ping/#features)
* [Pingdom](https://www.pingdom.com/)

### Inspiration
* [plausible](https://plausible.io/)

### API
* [docs.pingdom.com/api](https://docs.pingdom.com/api/#section/HTTP1.1-Status-Code-Definitions)

### Features

```
- User
    ! Settings
    - has_many: Organisation(s); @anderstornqvist; @functionbox.io; 
    + can create an Organisation;

Organisations
   ! Settings
   - has_one: Owner
   - has_many: Admins (members ??)
   - has_one: Account
   - has_many: Projects 
   + Owner can transfer membership to an admin  

- Account
  ! Settings
  ! CreditCard
  - has_many: admins
  
Projects (pingdom.com, what-ever-you-want)
   ! Settings
   - has_one: owner
   - has_many: admins
   - has_many: members
   - has_many: pings
   - has_many: checks



```