## Getting Started

### Configuring the provider

#### Using a `credentials.tfvars` file

```
cp credentials.tfvars.tpl credentials.tfvars
```

Edit the `credentials.tfvars` and fill in your IBM Cloud API key as well as your IaaS/SL username and API Key. 

#### Using environmental variables

```
export IC_API_KEY="ibm_bx_api_key"
export SL_USERNAME="ibm_sl_username"
export SL_API_KEY="ibm_sl_api_key"
```