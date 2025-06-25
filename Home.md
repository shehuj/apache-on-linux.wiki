#  Welcome to the apache-on-linux wiki!
I will take you through a structured approach to:

    Create user groups, user directories and add files to each directory.
    Create and add users to the appropriate groups.
    Set appropriate permissions.
    Create and assign user passwords.
    Enforce strict isolation so users can only access their own profiles and not the profiles of others.

Why This Matters

In many organizations, Linux servers support multiple teams; Developers, Operations, and Data Analysts for example, while keeping environments secure and private.
This is essential because as it helps Engineers to:

    Maintain Consistency & Avoiding Mistakes
    Doing things manually is prone to forgetting steps. Automation ensures every server is locked down the same way every time.
    Saves Time, A Lot of It:
    Tasks that could take hours (like applying updates or configuring firewalls) happen in minutes, freeing you for more important work.
    Security You Can Trust:
    Keeping environments consistent protects against misconfigurations, one of the most common causes of breaches.
    Compliance Made Easy:
    Automatic setups create logs, proof you followed the rules, making audits straightforward.
    Built for Modern Security (DevSecOps & Zero Trust):
    It aligns with current best practices like granting minimum privileges, isolating apps, and patching as soon as updates are available.

Let’s dive into it.

First we will go through the manual process, I will show you exactly what is happening every step of the way, I will share a github repo that you can clone and automate the entire manual process with just one click/command and complete the entire manual process in a more shorter time.
Step 1: Define Your Teams; Create Groups & Directories

First, we will create the necessary groups if they don’t already exist: