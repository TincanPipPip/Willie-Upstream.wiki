### Requirements

- Local AMP stack setup (e.g. LAMP, MAMP, XAMPP etc)
- Composer
- Node.js
- Terminus

### Installation

- Create your local project root folder, and run:

```
terminus site:create --org 6fd67fed-73b4-4aec-b1b2-b4b96ef29e22 --region EU -- <site_name> <site_label> 776f0434-bcbd-4c7b-bdf9-779ead9cee03
```

- From the Pantheon dashboard open the dev url (`Visit Development Site`)
- Install Wordpress as normal, saving login info to a new TClients Site
- Set the site to run in `sFTP` mode
- **TODO**