# Licensing

## Offline license

In the effect controls, open **License / Activate…** and copy the Mac identifier. Send it to the publisher and import the `.eflicense` file you receive. FlareForge stores the license in `~/Library/Application Support/FlareForge/license.eflicense`. The studio and its preview work before activation; rendering in After Effects requires a valid FlareForge license.

To issue a license from the repository root, use your private publisher key and the identifier copied by the customer:

```sh
python3 tools/license_admin.py issue --product FlareForge \
  --private-key .license-issuer/seller.private.pem \
  --customer 'Customer name' \
  --machine 'EF1-FULL_IDENTIFIER' \
  --output .license-issuer/customer-flareforge.eflicense
```

Add `--expires '2027-12-31T23:59:59Z'` for a time-limited license. The machine identifier and the default verification key are shared with ElementForge. Each signed file authorizes only the product named at issue time. To build FlareForge with another public key, pass `-DFLAREFORGE_LICENSE_PUBLIC_KEY=/path/to/LicensePublicKey.txt` to CMake.

## Online activation with a Gumroad key

Build with your Gumroad product id to add the **Activate with a Gumroad key…** and **Buy on Gumroad…** buttons to **License / Activate…**. Without an id, the plugin stays 100% offline.

```sh
cmake -S flare -B /tmp/flareforge-build -DAE_SDK_ROOT=/path/to/AfterEffectsSDK \
  -DCMAKE_BUILD_TYPE=Release \
  -DFLAREFORGE_GUMROAD_PRODUCT_ID=YOUR_PRODUCT_ID \
  -DFLAREFORGE_GUMROAD_URL=https://youraccount.gumroad.com/l/flareforge \
  -DFLAREFORGE_GUMROAD_MAX_USES=2
```

In Gumroad, enable **Generate a unique license key per sale** for the product and copy its *product id* (Product → Content → License key). The customer pastes the key; the plugin sends it to `api.gumroad.com/v2/licenses/verify`, rejects refunded, disputed or cancelled purchases, and limits the key to `MAX_USES` Macs (Gumroad's counter only increments on a Mac's first activation). The activation is remembered in `~/Library/Application Support/FlareForge/gumroad.json`, then works offline and is re-verified in the background every 3 days; it expires after 30 days without a successful verification. No network request is made during rendering. A valid `.eflicense` file is still accepted in parallel.

Limitation: this activation file is not signed (Gumroad does not sign its responses). It deters casual sharing but does not stop a determined user. For stronger protection, issue signed `.eflicense` files.
