# API Reference

## Bill
* `groups(array $queryParams): Array|Object`
* `list(array $queryParams): Array|Object`
* `fetch(string $billId): Array|Object`
* `validate(array $data): Array|Object`
* `vend(array $data): Array|Object`
* `fees(array $data): Array|Object`
* `validateCopy(array $data): Array|Object`

## Country
* `transferCurrencies(): Array|Object`
* `byCurrency(string $currency): Array|Object`

## Payment
* `initiate(array $data): Array|Object`
* `charge(array $data): Array|Object`
* `recurring(array $data): Array|Object`
* `chargeByTag(array $data): Array|Object`
* `validateUser(array $data): Array|Object`
* `fees(array $data): Array|Object`
* `getExchangeRate(array $data): Array|Object`

## Transaction
* `verify(array $data): Array|Object`

## Transfer
* `sendMoney(array $data): Array|Object`
* `watuWallet(array $data): Array|Object`

## Verify
* `bvn(string $bvn): Array|Object`
* `bin(string $bin): Array|Object`
* `accountNumber(array $data): Array|Object`
* `verify(array $data): Array|Object`

## Watupay
* `getApiKey(): String`
* `setApiKey(string $apiKey): void`

## WatupayEncryption
* `encrypt(string $data, string $key, string $iv, int $blockSize, string $mode): String`