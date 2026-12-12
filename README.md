# Learning the Acquisition Operator

**Bayesian Inverse Problems for Customer Targeting with Sparse Conversions**

A personal research project (work in progress), based on considerations regarding a fully automated customer acquisition pipeline (which is also work in progress), by Nico Krebs.

## Idea

Customer acquisition is formulated as a Bayesian inverse problem. Businesses and potential customers are embedded as vectors in a shared latent space (digital-twin paradigm). An *acquisition operator* maps a business to a distribution over likely customers.

## Approach

1. **Prior:** an informative prior is elicited from the business's own description of its customer base.
2. **Update:** the prior is refined with positive-unlabeled (PU) learning. Recent customers are the positives and the rest of the population is unlabeled.
3. **Targeting:** the posterior identifies a sparse set of high-probability prospective customers.
4. **Dual problem:** inverting the learned operator matches a consumer to the service providers best suited to them.

## Files

- `main.pdf`: the write-up

