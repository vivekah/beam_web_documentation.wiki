### User
> The individual user of the SDK. The process of registering a user is outlined below. 
### Store
> An instance of each individual storefront per brand, if applicable. If not applicable (e.g., for an ecommerce brand), post code will be used as a location indicator
### Transaction 
> Each instance where a user can choose a nonprofit is referred to as a transaction. Each transaction is related to a store as a many-to-one relationship. Each transaction has a unique ID. This will be used to identify each transaction. It’s important to store the ID should the transaction need to be cancelled.
### Cause
> A categorization for all nonprofits working to achieve a common social outcome (e.g., Sustainability)
### Nonprofit
> An organization to which users can direct a donation. Each store supports at most 4 nonprofits. 
### Impact
> The Impact of the user on a per-nonprofit basis. This is shown in the integration as a progress bar & percentage representing the amount the user has directed towards a tangible goal for the nonprofit. Impact objects are associated with both a User & a Nonprofit. 
### Community Impact
> This refers to the impact of the entire all customers have made together for each nonprofit. This is represented in the SDK as a progress bar indicating the aggregate amount the community has directed towards the nonprofit, over the goal amount which is associated with the indicated milestone (e.g, funding a year of school for underserved kids).