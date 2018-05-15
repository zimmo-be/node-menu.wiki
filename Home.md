# Node-menu

This library objectifies HTML navigation trees (aka menus). It helps you
with building, rendering and detecting the current and/or ancestor states.

Although this is not intended to be a real port, this library is greatly
inspired by [KnpMenu](https://github.com/KnpLabs/KnpMenu/) written in PHP.

* [Getting started](#getting-started)
* [Matchers and voters](https://github.com/zimmo-be/node-menu/wiki/matchers-and-voters)

## Getting started

Make sure you have installed the Core package:

```
npm install @node-menu/core
```

After installation, you should start by defining a menu:

```javascript
const { Menu, MenuItem } = require("@node-menu/core")

const topMenu = new Menu("topMenu", {
    children: [
        {
            label: "Home",
            href: "/",
        },
        {
            label: "Our team",
            href: "/team",
            children: [
                {
                    label: "Sales team",
                    href: "/team/sales",
                }
            ]
        },
        {
            label: "Services",
            href: "/services",
        }
    ]
});

// You can also add menu's by calling Menu::addChild
topMenu.addChild("Contact us", {
    href: "/contact"
});

// Or, create your MenuItem instance yourself
const jobsMenu = new MenuItem("Jobs", { href: "/jobs" });
topMenu.addChild(jobsMenu);

// This works in an infinite number of levels
const applyMenu = jobsMenu.addChild("Apply now", { href: "/jobs/application" });
```

Note: The root node of your menu is an instance of `Menu`,
children and other decendants are instances of `MenuItem`.
