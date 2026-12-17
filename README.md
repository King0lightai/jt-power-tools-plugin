# JT Power Tools for Claude

This is the public mirror of the JT Power Tools plugin for Claude. It adds the
JT Power Tools connector and a set of skills that show Claude how to work in
your JobTread account: check a budget line before changing it, show you every
change before it is made, and ask before anything reaches a customer or a Vendor.

The connector reads and changes your JobTread account: its tools can send documents
and messages, delete records, record payments (it never moves money) and change
customer and Vendor access. The plugin's README, in `plugins/jt-power-tools/`, names
each tool and what asks you to confirm.

You need a JT Power Tools plan that includes AI connections (Power User or
above). Installing the plugin connects nothing by itself: you still sign in, and the same key levels and roles
apply. The skills are plain text and hold no keys.

Install in Claude Code:

```
/plugin marketplace add King0lightai/jt-power-tools-plugin
/plugin install jt-power-tools@jt-power-tools
```

More at https://jtpowertools.com. The plugin's own README is in
`plugins/jt-power-tools/`. This repo is generated from the JT Power Tools source;
please do not open pull requests here.

License: all rights reserved (see LICENSE).
