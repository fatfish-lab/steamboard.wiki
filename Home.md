<img width="759" height="214" alt="image" src="https://github.com/user-attachments/assets/57bd9abf-9979-4c83-b5aa-79553830dc4b" />



Welcome! This Wiki page will help you install, setup and use Steamboard.



## Prerequisites

In order to use Steamboard, you need:
* A computer running on PC/Mac/Linux
* A Steamworks partner account



## Getting started

1. Download & install Steamboard ([Steam](https://store.steampowered.com/app/3902810/Steamboard/), [App Store](https://github.com/fatfish-lab/steamboard-private/blob/main), [GitHub](https://github.com/fatfish-lab/steamboard/releases))
2. On the first run of the app, your will be asked to enter your Steam Financial API Key. To obtain it:
    1. Connect to your Steamworks partner dashboard
    2. Go to the [Manage Groups](https://partner.steamgames.com/pub/groups/) page
    3. Create a new Financial API Group (fig. 1)
    4. Copy the API Key and enter it in Steamboard. Your key will be encrypted (AES-256-GCM) using a randomly generated password stored in your OS's keyring service, preventing you to re-enter your key each time you open the app while keeping it securely saved in your computer.

_fig 1_

<img width="267" height="150" alt="image" src="https://github.com/user-attachments/assets/e787639c-50f0-47f1-8c59-83d560d075d0" />



## Usage

Once you are authenticated using the API key, Steamboard will automatically start to download the complete history of sales the Financial API Group has access to. You can use the app during the synchronization - the app retrieves your sales from most recent to oldest.

> This initial sync might take a while depending on how many sales there are. This only has to be executed once.

Steamboard has three main tabs:
* Overview: Shows different views of your sales.
* World: A pretty 3D globe representing your sales by country.
* Export: Allows you to export the data (in a CSV file or to your clipboard).

Each of these tabs take into account the time range selected in the dropdown menu (fig. 2)

_fig. 2_

<img width="238" height="315" alt="image" src="https://github.com/user-attachments/assets/c5c9f4e7-71eb-4703-8935-51aaa8e8c94c" />


## Data storage

Steamboard stores all the sales data retrieved from Steam's backend into an SQLite database located in your app data folder. Removing/renaming this database file will force you to re-enter your API key, and Steamboard will have to re-synchronize all of your sales data.

The database also store your settings and API key. Only the API key is encrypted.



## Credits & support

Steamboard is developed by [Fatfish Lab](https://fatfi.sh/discover) and [Bubblebird Studio](https://bubblebirdstudio.com/). Support us by buying our games and products or by donating.
