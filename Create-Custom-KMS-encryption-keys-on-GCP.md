# Goals

Creation of custom KMS encryption keys on GCP used to configure from OSD GCP CCS clusters during installation (Wizard step : Cluster settings > Details : Additional encryption)

## Steps
1. Download and install the [gcloud tool](https://cloud.google.com/sdk/docs/install) 
1. Run command to login `$ gcloud auth login`
1. Select your account and confirm the login message on the browser.
1. Run command to set your project `$ gcloud config set project <PROJECT_ID>`
1. Launch/Go to GCP web console and go to Security > Key management sections.
1. Create a Keyring configuration. Say keyring name as `keyring-name` and select key ring location as `global`
1. Create a Key with a valid name. Say keyname as 'key-name`
1. Launch/Go to GCP web console and go to IAM -> Service account section.
1. Create an IAM user with the configuration like below.
1. service account name : provide a valid name. 
1. service account ID : provide a valid id.
1. Click "Create" and continue
1. Assign below roles to the IAM user created by the service account
> 1. Cloud KMS CryptoKey encrypter/Decrypter
> 1. Compute Admin
> 1. DNS administrator
> 1. Service account admin
> 1. Security admin
> 1. Service account key admin
> 1. Service account user
> 1. Storage admin

1. Run the command on your local to bind the SA to the keyring
1. `gcloud kms keys add-iam-policy-binding <KEYNAME> --keyring <KEYRING NAME> --location global --member serviceAccount:<KEYRINGSA>@<GCP PROJECTID>.iam.gserviceaccount.com --role roles/cloudkms.cryptoKeyEncrypterDecrypter`

1. Run command to the SA you used for the cluster creation
1. `gcloud kms keys add-iam-policy-binding <KEYNAME> --keyring <KEYRING NAME> --location global --member serviceAccount:osd-ccs-admin@<GCP PROJECT ID>.iam.gserviceaccount.com --role roles/cloudkms.cryptoKeyEncrypterDecrypter`

1. Run the command to the GCP project number.
1. `gcloud projects describe <GCP PROJECT ID>`

1. Run the command below to add the default SA to the keyring
1. `gcloud kms keys add-iam-policy-binding <KEYNAME> --keyring <KEYRING NAME> --location global --member serviceAccount:service-<PROJECT NUMBER>@compute-system.iam.gserviceaccount.com--role roles/cloudkms.cryptoKeyEncrypterDecrypter`
