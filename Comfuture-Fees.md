## 1.基本概念
transaction_payment: 交易手续费(只要是发生在链上的，都会扣除), 转给系统销毁

service_fee: 拍卖服务费, 转给NFT拍卖平台

tax_fee: NFT拍卖版税, 转给NFT创作者

remint_fee: NFT二次创作费, 转给NFT拍卖平台

## 2. transaction_payment
transaction_payment = (base_payment + call_payment) + bytes_payment + tip(小费, 加快上链) + extra_payment

 

例如:

remint_transaction_payment_1

= (base_payment + call_payment) + bytes_payment + tip

= (base_payment + call_payment) + 1_bytes_payment + 0

= 1.5145 MINI

![image](https://user-images.githubusercontent.com/8869892/153552802-a837c8a9-d82a-4d74-965e-b9a985b2fc3f.png)


remint_transaction_payment_2

= (base_payment + call_payment) + bytes_payment + tip

= (base_payment + call_payment) + 1025_bytes_payment + 1

= 3.1977 + 1

= 4.1977 MINI

![image](https://user-images.githubusercontent.com/8869892/153557721-e43b220f-8991-44ad-81ec-73e6f8d781a4.png)


## 3. service_fee
service_fee = nft_price / 10000 * fee_point

fee_point 取整 [0, 255]

当前 fee_point = 250, 收2.5%的拍卖服务费给pallet_auction admin系统账户

pallet_auction admin系统账户为None时，不收取service_fee

## 4. tax_fee
tax_fee = nft_price / 10000 * tax_point

tax_point 取整 [0, 255]

由user remint时设定, 最大税率 2.55%

## 5. remint_fee
remint_fee = 2^remint / 100 * remint_point

remint_point 取整[0, 255]，调节范围1%~255%

当前remint_point = 25,  所以第一次remint时，remint_fee = 1 * 25% = 0.25 MINI

| remint | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|-|-|-|-|-|-|-|-|-|-|
|remint_base	|1	|2	|4	|8	|16	|32	|64	|128	|256|
|remint_point=25	|0.25	|0.5	|1	|2	|4	|8	|16	|32	|64|

## 6. Bid and Remint

Bid pay = transaction_payment + nft_price = transaction_payment + (service_fee + tax_fee + to_seller)

Remint pay = transaction_payment + remint_fee