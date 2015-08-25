# Review Aug 25, by Andrei Hegedus 

**Usability**
- Application Name in app drawer should be 'Blood Donor', not 'ParseStaterProject'
- Make sure that list item sizes (i.e height) are according to [UX guidelines](http://www.google.ro/design/spec/layout/metrics-keylines.html#metrics-keylines-keylines-spacing)s, in order to provide a nice user experience.
- On CENTERS tab, the map button should probably be placed on the action-bar. To generate action bar UI resources, check out: http://romannurik.github.io/AndroidAssetStudio/index.html
- on BLOODGROUP consider using GridView or TableLayout instead of ListView. Notice how the blood-groups are not aligned in a column.
- on My Profile the labels should be aligned in a column.
- on My Profile move Save and Sign out to Action-bar as action items.

**Implementation**
- Rename project directory in GitHub to BloodDonor from ParseStarterProject
- Please do the same with package!
- Update .gitignore to ignore all /build directory.
