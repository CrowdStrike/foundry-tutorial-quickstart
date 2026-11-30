![CrowdStrike](/images/cs-logo.png)

[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)<br/>

# Foundry Quickstart

> A basic "Hello World" app with Foundry.

> [!IMPORTANT]  
> To view this tutorial and import the app, you need access to the Falcon console.

This code is the result of following [A Practical Guide to Building a Falcon Foundry App for the First Time](https://www.crowdstrike.com/tech-hub/ng-siem/a-practical-guide-to-building-a-falcon-foundry-app-for-the-first-time/).

## Prerequisites

- Falcon Insight XDR, Falcon Next-Gen SIEM, or Falcon Foundry. The base [execution entitlement tier](https://docs.crowdstrike.com/access?ft:originId=oe5fed33) includes 10,000 action executions a month and 1 GB of collection storage.
- The latest version of the Foundry CLI (instructions below)

### Install the Foundry CLI

You can install the Foundry CLI with Homebrew on Linux/macOS.

**Linux and macOS**:

Install [Homebrew](https://docs.brew.sh/Installation). Then, add the Foundry CLI repository to the list of formulae that Homebrew uses and install the CLI:

```shell
brew tap crowdstrike/foundry-cli
brew install crowdstrike/foundry-cli/foundry
```

**Windows**:

Download the [latest Windows zip file](https://assets.foundry.crowdstrike.com/cli/latest/foundry_Windows_x86_64.zip), expand it, and add the installation directory to your PATH environment variable.

Verify it's installed correctly:

```shell
foundry version
```

## Getting Started

Clone this repository to your local system, or [download it as a zip file](https://github.com/CrowdStrike/foundry-tutorial-quickstart/archive/refs/heads/main.zip).

```shell
git clone https://github.com/CrowdStrike/foundry-tutorial-quickstart
cd foundry-tutorial-quickstart
```

Log in to Foundry:

```shell
foundry login
```

You don't need to select any specific permissions since this is just a hello world app.

- [ ] Run RTR Scripts
- [ ] Run, execute, and test Workflows
- [ ] Run, execute, and test API integrations
- [ ] Run, execute, and test LogScale queries
- [ ] (optional) Generate mock data to test your app

Deploy the app:

```shell
foundry apps deploy
```

> [!TIP]
> If you get an error that the name already exists, change the name to something unique to your CID in `manifest.yml`.

Once the deployment has finished, you can release the app:

```shell
foundry apps release
```

Next, go to **Foundry** > **App catalog**, find your app, and install it. Select the **Open App** button in the success dialog.

> [!TIP]
> If the app doesn't load, reload the page.

## Links

This example uses the following CrowdStrike products:

* [Falcon Platform](https://www.crowdstrike.com/platform/)
* [Falcon Foundry](https://www.crowdstrike.com/platform/next-gen-siem/falcon-foundry/)

## Help

Please post any questions as [discussions](https://github.com/CrowdStrike/foundry-tutorial-quickstart/discussions) in this repo, ask for help in our [CrowdStrike subreddit](https://www.reddit.com/r/crowdstrike/), or post your question to our [Foundry Developer Community](https://community.crowdstrike.com/groups/foundry-developer-community-82).

## Support

The foundry-tutorial-quickstart repo is the resulting code from doing the Foundry Quickstart tutorial. While not a formal CrowdStrike product, foundry-tutorial-quickstart is maintained by CrowdStrike and supported in partnership with the open source developer community.

## License

MIT, see [LICENSE](LICENSE).
