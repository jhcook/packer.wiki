Welcome to my packer wiki! This repository uses Hashicorp's Packer to provide up-to-date builds of platforms that I use in my consulting practice and personal projects. 


The wrapper script in each platform's major revision watches a mirror for updates. When a relevant update is detected, a new build is performed. The builds push an artefact to Atlas for worldwide consumption. The builds are manually invoked for critical updates or situations where subscriptions are required to access relevant data. 

The long-term intention is to maintain cohesiveness across all platforms and minimise replication of code as this greatly increases the impact of updates. There are further iterations that will lead to breakage on updates, so watch tags and announcements. Please raise issues in this project for immediate attention.