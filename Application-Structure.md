# Goals

We'd like:

1. interactive functionality in the default web user interface.
1. a web interface that works without JavaScript and renders in all browsers.
1. a web application that's easy to host and serve.
1. an integrated toolchain that builds and tests all our assets (code, stylesheets, markup).
1. an automated method of deployment to production.
1. a simple query language, with a user interface that's easy to understand.

We have: 

- Text files.
- PDF documents.
- Images (PNG, JPEG, GIF).
- Audio (MP3).

In the future, we might have:

- User Generated Content UGC.
- Comments / Discussions.
- Maps.
- Videos.

# High-Level Components

1. HTTP Server
1. Search Service
1. Dynamic Web Client 
1. Static Web Client
1. Mobile Web Client 
1. iOS Mobile Client?
1. Android Mobile Client?
1. Usage Analytics

## Client Components

### Web Application

Right now, it might be possible to get away without any or much server-side logic (besides a search service).  In the future, we'll need a way to manage UGC.  For interactivity in the browser, we use JavaScript or something that transpiles to it.

React makes server-side rendering easier because the React DOM emits HTML to send to the client.  The predictability of component behavior and interaction is a bonus worth consideration.

To support JavaScript-disabled users, we render HTML on the server using the client bundle.  Interactive actions are encoded into a HTTP request that allows the next page to be server rendered.  This means that a plain HTML fallback behavior must be available for common actions.

## Server Components

### Search Service

Currently Apache SOLR, proxied behind a thin Ruby API.

### HTTP Server

Currently nginx.

### Web Application

The server component of the application should either be cross-platform or negligibly cheap to host.  The host runs prefers Microsoft Windows.  If feasible, participating sites would like local mirrors and they currently only run Microsoft Windows.  The current solution is a virtualized container.

# References

## Isomorphic Rendering

1. [Isomorphic JavaScript: The Future of Web Apps](http://nerds.airbnb.com/isomorphic-javascript-future-web-apps/). AirBnB, 11/11/13
1. [Masterclass: Isomorphic JavaScript](http://www.slideshare.net/spikebrehm/a-28174727), AirBnB, 12/11/13
1. [How to Implement Node + React Isomorphic JavaScript & Why it Matters](https://strongloop.com/strongblog/node-js-react-isomorphic-javascript-why-it-matters/), StrongLoop, 10/06/15