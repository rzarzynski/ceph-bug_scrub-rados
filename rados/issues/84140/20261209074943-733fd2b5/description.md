i am working on ceph-volume support for "cryptsetup --hw-opal-only" (SED / OPAL)

for software dmcrypt, 'osd new' already takes cephx_lockbox_secret + dmcrypt_key, stores the luks key under dm-crypt/osd/<fsid>/luks and creates client.osd-lockbox.<fsid> with a cap to get that key.
for OPAL i also need the OPAL Admin1 PIN later (zap / cryptsetup erase). In a TPM2 context ("--with-tpm"), this PIN is not the luks key and it is not recoverable from TPM, it means that for now i have to pass it via an environment variable "CEPH_VOLUME_OPAL_ADMIN_KEY", passing it via env is ok works for lab but not for production: as a user i don't want to manage/remember a separate admin PIN per OSD across a large number of devices.

What would be nice on "osd new":
1/ accept an extra secret in the JSON, (ex: 'opal_admin_key' ?)
2/ store it in config-key (ex: dm-crypt/osd/<fsid>/opal-admin ?)
3/ extend the lockbox client caps so it can do a 'config-key get' on that key as well (in addition to .../luks)

ceph-volume would send the PIN at prepare and read it back at zap the same way it does for the luks key.

NOTE: if opal_* in the mon feels too "hardware specific", i'm fine making this a generic dmcrypt/lockbox extension instead (extra management secret on "osd new" + config-key + lockbox get cap), ceph-volume would map the opal Admin1 PIN onto that.
(the OPAL naming here is just to explain my use case)
