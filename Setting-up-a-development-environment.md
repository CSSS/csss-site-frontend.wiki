# Prerequisites
You will need:
* SSH Keys
    * You'll need these to access git in the preferred way, through SSH
    * Follow [this](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) on how to do it
* `git`: latest versions work fine, I have never encountered issues with versions of git before
    * To interact with the repo
* `node` and `npm`:
    * To install the dependencies of the project
    * You may want to use [Node Version Manager](https://github.com/nvm-sh/nvm) `nvm` to manage your Node version, in case you're working on other Node projects

# Development
0. If you're not on the W3 committee you won't be able to submit changes to the main repo. You will need to [fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo) it first.
<img width="1234" height="48" alt="image" src="https://github.com/user-attachments/assets/2eda6d1e-4462-4d2c-89d4-77b8f08324ef" />

1. Clone the repo (use SSH):
```shell
git clone git@github.com:CSSS/csss-site-frontend.git # if you forked the repo use your forked URL
```

2. Install the dependencies:
```shell
npm install
```

3. Start the frontend server:
```shell
npm run start # will run some pre-build scripts
or
ng serve # only works after building
```

4. Access the site on your browser at `localhost:8080`. You're all done!

# Optionals
The following sections describe options that can help you develop you features.

## Serve the site locally
You can serve the website over your local network, so you can test it on a different device in the same network. You might need to open ports depending on your host device (that's out of scope for this wiki).

**DO NOT DO THIS ON A PUBLIC NETWORK**

Run the following command:
```shell
ng serve --host=0.0.0.0
```
You can then access the site on the other device at `http://<IP of hosting device>:8080`.