# MXRoute Bitwarden Alias Plugin

![Docker Image Version (latest semver)](https://img.shields.io/github/v/tag/bfpimentel/bitwarden-mxroute?label=latest&logo=github&style=flat-square)
![GitHub last commit](https://img.shields.io/github/last-commit/bfpimentel/bitwarden-mxroute?logo=github&style=flat-square)

A Bitwarden plugin (via "Addy.io" integration) for MXRoute.

This repository is a personal focused on a cut down bitwarden-based email alias serveo

It allows Bitwarden to generate email aliases directly on your MXRoute domains.

## ⚠️ Disclaimer

Don't expose this to the internet. No one has audited it for security.

I'm not responsible for any use.

## Installation

### Environment Variables
1. Configure the environment variables in a `.env` file or inside `docker-compose.yml`:
   ```bash
   SERVER_API_TOKEN=your_secure_token_here
   MXROUTE_SERVER=<your_server>.mxrouting.net
   MXROUTE_USERNAME=<control_pane_username>
   MXROUTE_API_KEY=<control_pane_api_key>

   DEBUG=false # Optional for debugging the server
   SERVER_ADDRESS=http://bitwarden-mxroute-server:6123 # Optional for web app
   ```

### Installation: Docker 

1. Cloneng
   ◦ `git clone --recurse-submodules` when you first clone
2. Configuring
   ◦ `git config --global submodule.recurse true`
3. Updating
    - `git -C build pull && git commit -am "bump build". 

The application will be running on `http://localhost:6123` by default.

## How to use

This plugin makes **Bitwarden**'s app or plugin the interface for generating Mxroute account email aliases.

After some initial configuration all you have to do anytime you want to make a new alias change the value of one value to the domain of the person asking you for an email address and a new email alias will be generated.

E.g.
   - Walmart wants my email address.
   - I open bitwarden and tap g **enerate"* beside **username**.
   - The field already contains `target=microsoft.com,destination=me@my-domain.com,domain=my-domain.com` from the last time I used the app
   - I change,
     `target=microsoft.com,destination=me@my-domain.com,domain=my-domain.com` -> to ->
      `target=walmart.com,destination=me@my-domain.com,domain=my-domain.com`
   - i tap generate
   - The plugin creates `com-walmart-26116@walmart.ca` and prefills bitwarden's user field
   - I click save
   - Profit.

### Configuration

Interact with the plugin through Bitwarden's **Generator** feature.

Configure Bitwarden's "Generator" feature in this way to enable MXRoute email generation:

1. Type: *Forwarded email alias*
2. Service: *Addy.io*
3. Email domain:
   A semi-colon deimited set of key-value pairs. This is the main interaction. **See below**
   ![Note]
   > All settings are configured through this field. There is no webui.
4. API Key: The value of **`SERVER_API_TOKEN`**.
5. Self-host server URL: `http://<server_address>:6123/`
7. Click the **"Generate email"** icon.

### Detailed Configuration

Add a string with these keys and your values to every Bitwarden client you want to generate aliases on. The **Email domain** field holds comma seperated `key=value` variables. E.g.

[!](**Example Input:**)
> `target=example.com,destination=hello@test.comxdomain=my-personal-domain.com`


| Option | Type | Required | Default | Description |
|--------|------|----------|---------|-------------|
| `domain` | String | yes | None | Your domain. |
| `destination` | String | yes | None | The other person's domait. |
| `target` | String | yes | None | Website domain used for default alias generation (for example, `example.com`). |
| `template` | String | no | None | Optional template override. Allowed: `<slug>`, `<hex>`. |
| `prefix` | String | no | None | Prefix added to the alias. |
| `suffix` | String | no | None | Suffix added to the alias. |
| `hex_length` | Number | no | 6 | Length of the random hex string. |
| `slug_length` | Number | no | 2 | Number of words in the slug. |
| `slug_separator` | String | no | _ | Separator between slug words. |
| `alias_separator` | String | no | _ | Separator between alias components. |

**Default Alias Format (when `template` is not provided):**
`{tld}-{host}-{MMYw}`

- `tld`: Last label of the target domain suffix.
- `host`: Registrable host label, truncated to 8 characters.
- `MM`: Zero-padded month.
- `Y`: Last digit of year.
- `w`: Week in month using day buckets (`1..5`).

**Result:** `com-example-0261@test.com` (example for February 2026, week 1)

> **Note:** If you encounter issues, try clearing the extension cache.

## Web App & API

This project includes a web interface for managing aliases and an API for direct access.

- **Web App:** `http://localhost:6124` (default)
- **API Status:** `GET /`
- **List Aliases:** `GET /list/<domain>`
- **Add Alias:** `POST /add`
- **Delete Alias:** `DELETE /delete/<alias_email>`

## Browser Extensions

This project provides a helper browser extension (Chrome & Firefox) that allows you to easily generate option strings and manage your aliases without opening the full web app.

1.  **Download:** Download the `mxroute-bitwarden-extension.zip` artifact from the latest [release](https://github.com/bfpimentel/bitwarden-mxroute/releases/latest) or from the latest [GitHub Actions run](https://github.com/bfpimentel/bitwarden-mxroute/actions).
2.  **Unzip:** Extract the zip file to a folder.

### Chrome / Edge / Brave

1.  Go to `chrome://extensions/`.
2.  Enable **Developer mode** (top right toggle).
3.  Click **Load unpacked**.
4.  Select the folder where you extracted the extension.

### Firefox

1.  Go to `about:debugging#/runtime/this-firefox`.
2.  Click **Load Temporary Add-on...**.
3.  Select the `manifest.json` file inside the extracted folder.
