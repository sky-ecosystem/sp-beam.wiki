# Stability Parameter Bounded External Access Module (SPBEAM) ‐ Facilitator Guide

The SPBEAM module enables authorized facilitators to update three types of rates in the Maker system:
- Stability fees for collateral types (`duty`)
- Dai Savings Rate (DSR)
- Sky Savings Rate (SSR)

This guide explains how to effectively use the contract to update these rates while respecting the configured constraints.

## Key Constraints

### Time-Based Constraints

The contract enforces a global cooldown period (`tau`) between rate updates. This means:
- After any rate update, you must wait for `tau` seconds before executing another update
- This applies to ALL rates - even if you update DSR now, you cannot update SSR or any ilk `duty` until `tau` seconds have passed
- The cooldown is global, not per-rate

Example timeline:
```
Time 0:     Update DSR from 4% to 5%
Time 0-3600: Cooldown period (assuming tau = 3600 seconds)
Time 3600+:  Next update allowed (any rate can be updated)
```

### Rate Constraints

Each rate (ilk, DSR, SSR) has three configured constraints:
- `min`: Minimum allowed rate in basis points
- `max`: Maximum allowed rate in basis points
- `step`: Maximum allowed change in basis points per update

The step constraint allows rates to move gradually over multiple updates. After each update, the new rate becomes the reference point for the next allowed step change.

Example:
```
For a rate with:
min = 0 (0%)
max = 1000 (10%)
step = 100 (1%)

Current rate: 500 (5%)
Allowed range for next update: 400-600 (4%-6%)

```

## Executing Rate Updates

### Parameter Format
To execute a rate update, you need to provide the updates in the parameter field. The format is the following:
```
Single Update:
[UPDATE1]

Batch Update:
[UPDATE1, UPDATE2, ...]
```
Where each update contains:

a. The hex encoded string of the ID, which can be calculated using the [Web3 type converter](https://web3-type-converter.onbrn.com/), where the ID (example: "ETH-A") is converted to a bytes32 value. It's important to also check the `apply padding` checkbox.

![img1](https://github.com/user-attachments/assets/b10a4be3-63a4-4b1c-b296-c257c95fcdfb)

b. The new rate in basis points (bps)

Example:
```
    UPDATE1 is setting "ETH-A" to 40bps.
    ENCODED UPDATE1: ["0x4554482d41000000000000000000000000000000000000000000000000000000", 40]

    UPDATE2 is setting "DSR" to 80bps.
    ENCODED UPDATE2: ["0x4453520000000000000000000000000000000000000000000000000000000000", 80]
```
With the above example, the parameter field should be:

```
[["0x4554482d41000000000000000000000000000000000000000000000000000000", 40],["0x4453520000000000000000000000000000000000000000000000000000000000", 80]]
```

The IDs are either the name of the ilk (eg. "ETH-A") or either "DSR" or "SSR".

### Safe Transaction Builder

1. In the transaction builder, paste the SPBEAM Address:
2. If the contract ABI isn't automatically added, it can be copied and pasted from the contract address on Etherscan
3. Select the `set` function
4. Fill the parameter field with the desired updates following the parameters described above.
5. Add the transaction and follow the usual signing process.

![img2](https://github.com/user-attachments/assets/62a07867-da28-4a94-90c6-1357cb4db173)

### Etherscan

Similarly, an almost identical process can be followed on Etherscan:
1. Go to the contract page and click on the `Write` button
2. Connect the signing wallet.
3. Select the `set` function
4. Fill the parameter field with the desired updates following the parameters described above.
5. Add the transaction and follow the usual signing process.

![img3](https://github.com/user-attachments/assets/920d95d1-ce20-4950-9b57-f3b4521062c2)

## Checking Rates and configurations

### Using MakerBurn
The easiest way to get collateral information is accessing the [makerburn](https://makerburn.com/#/rundown) website and searching for a specific collateral.

### Checking Ilks rates
Alternatively, it's possible to check the current rate of an Ilk directly on a block explorer, go to the `JUG` contract on etherscan, then go to `read contract`

Find the `ilks` function and use the same ID encoding described on `Parameter Format` section. The function will return 2 values, copy the `duty`

![img4](https://github.com/user-attachments/assets/999943b0-63bc-44d1-81b0-cc9438247fb7)

After that, head to the Conv contract, and call the `rtob` function with the `duty` value:

![img5](https://github.com/user-attachments/assets/2b1acbb9-b67b-4b35-898f-14f88ac44cf3)

The returned value will be the basis point rate.

### Checking DSR rate
To get the current DSR directly from the contracts, just head to the `pot` contract and read the `dsr` variable.

![img6](https://github.com/user-attachments/assets/042e2c5f-1242-44d5-8f5b-068ab4aa25b3)

To convert to a basis rate, just follow the same process described on `checking ilks rates` section.

### Checking SSR rate
Similarly, it's possible to read the `ssr` rate from the `susds` contract.

![img7](https://github.com/user-attachments/assets/01017bc2-a63b-4811-96c1-913aaa342f7a)

To convert to a basis rate, just follow the same process described on `checking ilks rates` section.


### Check configurations:
On the DSCP contract, call the `cfgs` function, passing the ID of the rate. This function will return the `min`,`max` and `step` on basis points.

![img8](https://github.com/user-attachments/assets/ba3c30cc-ef1f-4176-a66d-98b4f5da5614)

### Check TAU and TOC
On the DSCP contract on etherscan, on the `read contract` tab it's possible to find the current values for both TAU and TOC, as well other public variables.

![img9](https://github.com/user-attachments/assets/dba8ade6-5cb5-49b0-bf43-b5e95db3075c)


## Possible Errors and Solutions

### "SPBEAM/too-early"
- **Cause**: Attempting to update before the cooldown period (`tau`) has elapsed
- **Solution**: Wait until `tau` seconds have passed since the last update

### "SPBEAM/updates-out-of-order"
- **Cause**: Batch updates not ordered alphabetically
- **Solution**: Reorder your updates alphabetically by ID

### "SPBEAM/delta-above-step"
- **Cause**: Attempted rate change exceeds the maximum allowed step
- **Solution**: Break the change into multiple updates over time, each within the step limit

### "SPBEAM/below-min" or "SPBEAM/above-max"
- **Cause**: Proposed rate is outside the configured bounds
- **Solution**: Ensure your proposed rate is within the min-max range

## Best Practices

1. **Check Current Rates**: Before submitting updates, check current rates to ensure your changes are within step limits

2. **Verify Timing**: Confirm enough time has passed since the last update by checking the `toc` value

3. **Batch Efficiently**: When multiple rates need updates, batch them together to save gas and time, but remember:
   - Must be ordered alphabetically
   - All must respect their individual constraints
   - Must wait `tau` seconds since last update

4. **Emergency Situations**: If the contract is halted (`bad` = 1), no updates can be made until governance resolves the situation

## Rate Calculation Examples

### Example 1: Gradual Rate Increase
For a rate with `step = 100` (1%):
```
Current: 500 (5.00%)
Target:  800 (8.00%)

Required Updates:
1. 500 → 600 (wait tau)
2. 600 → 700 (wait tau)
3. 700 → 800
```

### Example 2: Multiple Rate Update
```
Current Rates:
DSR:   200 (2.00%)
ETH-A: 400 (4.00%)
SSR:   300 (3.00%)

Batch Update (must be ordered):
[
    {id: "DSR",   bps: 250},  // 2.50%
    {id: "ETH-A", bps: 450},  // 4.50%
    {id: "SSR",   bps: 350}   // 3.50%
]
``` 

# Testing

> [!IMPORTANT]
> Ensure you are using the `FacilitatorMsig` wallet listed below for any of the networks.  
> If you wish to test it using other wallets, please contact @oddaf or @amusingaxl.

## Sepolia

Addresses:

```json
{
  "Jug": "0x4ea1ec7787811fecfbb5d5cf62e0183444e68eda",
  "Pot": "0xea11e6d2ae236ebaf769b585a8b2169832e2528e",
  "SUsds": "0x518980f0a773a853b42166b3088fab6e5f876d75",
  "Conv": "0x92E361f15942C93A12a875De79E59784cEfB14D4",
  "SPBEAM": "0x52a1a4d26006273a24835126ce0626e671dca794",
  "FalicitatorMsig": "0xe1c6f81D0c3CD570A77813b81AA064c5fff80309"
}
```
Available collaterals and configurations:

```
Available IDs:
- ETH-A
- ETH-B
- ETH-C
- WSTETH-A
- WSTETH-B
- WBTC-A
- WBTC-B
- WBTC-C
- DSR
- SSR

Configs (same for all IDs):

- Min: 2_00
- Max: 30_00
- Step: 1_00

Current value (same for all IDs): 5_00

TAU: 5 minutes
```

Example transaction:
[Etherscan](https://sepolia.etherscan.io/tx/0x25f7185188ef0d6a1067281c97b8ff32233a0e8c1a6bf1df5d797453216629f8)