# 1. Prerequisites 📝✅

1. Laptop or Computer (Mac/Linux/Windows) 💻

2. Internet access 🛜

3. Practical working knowledge of a programming language, preferably one of the supported SDK languages listed below. 📝🔍👀

4. Git https://git-scm.com/book/en/v2/Getting-Started-Installing-Git 📝🔍👀

5. Your preferred development language tooling 💻📝*️⃣
> * Fastly currently supports the following languages with SDKs:
> > 1. JavaScript / NodeJS https://docs.npmjs.com/downloading-and-installing-node-js-and-npm
> > > * Compiling JavaScript applications for Compute requires a recent version of [Node.js](https://nodejs.org/) (>= 16.6). Before building the app, you also need to be able to install dependencies using the [npm package manager](https://www.npmjs.com/) or an alternative.
> > 2. Rust https://www.rust-lang.org/tools/install
> > > * Compiling Rust applications for Compute requires that you have rustup installed, along with Rust's stable channel and the wasm32-wasi toolchain. Install Rust and its dependencies using rustup so you can begin building Compute services. More detailed steps can be found at https://developer.fastly.com/learning/compute/#install-language-tooling under the "Rust" section.
> > 3. Go https://go.dev/doc/install
> > > * Compiling Go applications for Compute requires Go 1.21 or higher.
> > 4. TinyGo https://tinygo.org/getting-started/install/
> > > * Compiling TinyGo applications for Compute requires [TinyGo](https://tinygo.org/) 0.26.0 or higher.
> * You may also choose to use another language if you are prepared and able to compile your code to a WASM binary (This will be much more work and possibly too time-consuming during this workshop.)

6. Your IDE (Visual Studio Code) or code editor (VIM ftw!) ✅

7. (Mac only - this step is not required for Windows or Linux) Homebrew https://brew.sh/ (There are pre-built binaries for Linux/Windows.) 🍏

8. Install the Fastly CLI. 🖖

Fastly's CLI "fastly" is an [open-source](https://github.com/fastly/cli) command line tool for interacting with the [Fastly API](https://developer.fastly.com/reference/api). Use it to create services, manage backends and domains, upload VCL or build and deploy Compute packages. Convenient access to Fastly from where you are working with your code, or from your CI environment
https://developer.fastly.com/learning/tools/cli/#installing

9. Check the installation 🛠️

`$ fastly version`

# 2. Getting Started Instructions 🏃‍♀️

1. Create a new empty directory for your project and go into it

`mkdir stardust && cd stardust` (or the equivalent in your OS)

In this case we are naming the project "stardust" but feel free to use a name of your choice.

2. Initialise a project

`$ fastly compute init`

Follow the instructions in the prompts.
* If you are using JavaScript, you should say yes to run `npm install`.
* I am using the project name "stardust".

<img width="798" alt="Untitled 2" src="https://github.com/mandyscott/EdgeComputeWorkshop/assets/202191/85904dd5-9b00-4049-8ca2-2de9a577b6af">

3. Locally run and test

`$ fastly compute serve`
* You will see a warning about no backends defined, just ignore that for now.

![fastly-compute-init](https://github.com/mandyscott/EdgeComputeWorkshop/assets/202191/6c914c86-9295-4a8e-8470-afcd5fd69879)

Visit the URL provided in the output. It should look like this "http://127.0.0.1:7676". If everything works as expected you should see this in the terminal:

<img width="704" alt="Screenshot 2023-10-17 at 12 39 41 pm" src="https://github.com/mandyscott/EdgeComputeWorkshop/assets/202191/58c89ce3-6124-420a-958f-6634e070b9a5">

In your browser you should see this:

<img width="1164" alt="Screenshot 2023-10-17 at 12 40 15 pm" src="https://github.com/mandyscott/EdgeComputeWorkshop/assets/202191/9ee999b0-e1e0-4ef9-9636-44575e414e11">

# 3. Publish and Run on Fastly 📚🌟🌈

1. Use a token supplied to you in the Workshop, or create a new Fastly API User Token https://docs.fastly.com/en/guides/using-api-tokens (not an Automation token for now).

2. Set up your credentials in the Fastly CLI. This is optional until you reach the publish or deploy step and want to push your code to Fastly. For this, you will need your API Token.

`$ fastly profile create`

**Note:** if you did create an automation token in the previous step instead of a user token, you will need to supply the "--automation-token" flag. This is NOT required for a user token.

`$ fastly profile create --automation-token`

3. Push to Fastly

`$ fastly compute publish`

# 4. Exercises 📚✏️🤓

While not important for the first few simpler exercises, please be aware there are some considerations around the sizes of memory and data for Compute, see the links in section [5. Useful Links](https://github.com/mandyscott/EdgeComputeWorkshop/wiki/Workshop#5-useful-links-and-resources-)

## 1. Hello Universe 🔭⭐🪐

If you have not done so already following the instructions above, do `fastly compute init` for the language of your choice.

${\color{fuchsia}Challenge\space 1:}$ Update the contents of the page to include your name or some other recognisable change.

${\color{lightgreen}Hint:}$ In the HTML, I changed the title and replaced the iframe with my own content.

<img width="391" alt="Screenshot 2023-10-17 at 1 13 19 pm" src="https://github.com/mandyscott/EdgeComputeWorkshop/assets/202191/375d2a98-758a-4ed4-989c-250b0ba2dc78">

## 2. Serverless Concepts

${\color{fuchsia}Challenge\space2a: }$ Instead of serving a generated page (aka synthetic) from your app, setup a backend in your compute service to use https://green.fastlyforward.com.au/ and serve that as your page instead.

${\color{lightgreen}Hint: }$ Define a backend in the configuration (TOML file) and use it in your code.

**Helpful Links**
* https://developer.fastly.com/learning/compute/javascript/#communicating-with-backend-servers-and-the-fastly-cache
* https://developer.fastly.com/reference/compute/fastly-toml/#backends
* https://developer.fastly.com/learning/compute/#limitations-and-constraints

${\color{fuchsia}Challenge\space2b: }$ Using the Readthrough cache, provided by default in your language's Fastly SDK, change the ttl for a page.

${\color{lightgreen}Hint: }$ Use the built-in capabilities of the language SDK to change the TTL for your request.

**Helpful Links**
* https://developer.fastly.com/learning/concepts/edge-state/cache/#readthrough-cache

## 3. Load Balancing

${\color{fuchsia}Challenge\space3a: }$ .

${\color{lightgreen}Hint: }$ .

https://developer.fastly.com/learning/concepts/load-balancing/

## 4. Service Chaining and Shielding

If you are not already familiar with the concepts of service chaining and shielding, please have a quite look at:
https://developer.fastly.com/learning/concepts/service-chaining/
https://developer.fastly.com/learning/concepts/shielding/

Currently, Compute does not support some of the functionality you may be used to using in VCL, including:
- Compute supports setting cache......
- Compute does not support shielding

${\color{fuchsia}Challenge\space4a: }$ .

${\color{lightgreen}Hint: }$ .

## 5. Write your own template engine at the edge

https://developer.fastly.com/solutions/examples/template-engine-stream-transform/

${\color{fuchsia}Challenge \space5a: }$ .

${\color{lightgreen}Hint: }$ .

## 6. Use existing frameworks to build your service

We just launched [expressly](https://expressly.edgecompute.app/), a lightweight and minimalist routing layer for JavaScript apps running on Fastly's Compute@Edge, and inspired by the popular Node.js framework, [Express](https://expressjs.com/).
https://expressly.edgecompute.app/
https://www.fastly.com/blog/write-less-do-more-at-the-edge-introducing-expressly

${\color{fuchsia}Challenge\space6a: }$ .

${\color{lightgreen}Hint: }$ .

## 7. Use external APIs for enrichment

${\color{fuchsia}Challenge\space7a: }$ .

${\color{lightgreen}Hint: }$ .

## 8. BYO coding language

${\color{fuchsia}Challenge\space8a: }$ .

${\color{lightgreen}Hint: }$ .

# 5. Useful Links and Resources ⛏🧱

* [Glitch](https://glitch.com/) for an easy way to have a backend in your project
* [Compute Limitations and Constraints](https://developer.fastly.com/learning/compute/#limitations-and-constraints)
* [Fastly Account Resource Limits](https://docs.fastly.com/en/guides/resource-limits)
* [Glossary](https://developer.fastly.com/reference/glossary/)

Note: if you have a paid account, we can often increase these limitations to better suit your needs!

# 6. Solutions 👍👎🤔

These are suggested solutions, there are many other possibilities so these are just provided as a guide.

## Solution 1

Remove the iframe from the original HTML source and replace with content of your choice.

<img width="618" alt="Screenshot 2023-10-17 at 1 00 09 pm" src="https://github.com/mandyscott/EdgeComputeWorkshop/assets/202191/cb8baab2-e0f6-4746-aee3-bd3bac314b84">

## Solution 2a

