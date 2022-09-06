# Integration steps

0. Make sure that DApp interface is adopted for mobile platforms;
1. The simplest way to integrate Nova is by using [@polkadot/extension-dapp](https://www.npmjs.com/package/@polkadot/extension-dapp) package since Nova Wallet implements the same protocol as polkadot-js extension
2. Due to the specifics of mobile browsers, `window.injectedWeb3` might not be injected right at the start of page execution. The best practice is to either retry a few seconds later if `window.injectedWeb3` was not found or to allow user to trigger connection flow manually (e.g. by clicking on `Nova Wallet` icon)
3. Use ```window.walletExtension.isNovaWallet``` flag to determine that the Nova Wallet connection option is supported and allow the user to initiate it manually by choosing the option in the DApp interface. Feel free to use [brand kit](https://drive.google.com/drive/folders/10QbuBxVSASpUVYSGcW3e2gY4EzcR6p46) to display Nova Wallet icon for connection option in the DApp interface;

# Check integration

0. Deploy DApp with Nova Wallet integration on your testing environment and copy the url;
1. Download latest Nova Wallet application from our [website](https://novawallet.io);
2. Launch the app and create watch only wallet by using the default NOVA option or by providing your wallet's Substrate and Ethereum addresses;
3. Open DApp by pasting DApp url into the search field on DApps (Android)/Browser (iOS) tab;
4. Initiate connection in the DApp interface using Nova Wallet option and make sure that the wallet authorization screen appears in the Nova Wallet;
5. Accept connection in the Nova Wallet and make sure that DApp interface switches to the connected state (address from the Nova Wallet displays correctly);
6. Initiate transaction from DApp interface and make sure that the transaction confirmation screen appears in the Nova Wallet;
7. If you encountered any issues and want to debug website, you can do the following:
    * Contact us either [in telegram](https://t.me/novawallet) or by [by email](mailto://support@novawallet.io) to obtain debuggable build
    * Open web page you want to debug in debuggable version of Nova
    * If you are using Android, open Google Chrome on PC, go to `chrome://inspect/#devices` and connect to the debugger
    * You will be able to use standard set of devtools, such as console, DOM tree inspector and others
