# partner.PartnerAsset

`PartnerAsset` should go with just `partner.StockRecord` 

## Because
* `oscar` is just **one facade** over **many partners** NOT **taobao** style `shopping mall with many merchants` by default
* **one facade** is just fine for our current requirement, both `statistics` and `process flow` 


1. `Customer` scan `QR` for the specific asset to get `partner_code+serial_num`
1. `backend` resolve `stockrecord` with `partner_code+serial_num`
1. to be continued
