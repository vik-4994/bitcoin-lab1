# Завдання 1: Розгортання власної Bitcoin-ноди

Дата виконання: 2026-04-01

## 1. Клонування офіційного репозиторію та вибір версії

Для лабораторної роботи було клоновано офіційний репозиторій Bitcoin Core з GitHub у локальний каталог `bitcoin-src`:

```bash
git clone --branch v0.21.0 https://github.com/bitcoin/bitcoin bitcoin-src
cd bitcoin-src
git describe --tags --always
# v0.21.0

git rev-parse --short HEAD
# 95ea54ba08
```

Примітка: локальний каталог має назву `bitcoin-src`, але це той самий офіційний репозиторій `https://github.com/bitcoin/bitcoin`.

У репозиторії лабораторної роботи також збережено окремий snapshot вихідного коду в каталозі `bitcoin-source-v021/`, а локальні сумісні правки для сучасного macOS винесені у файл `bitcoin-source-v021-macos-compat.patch`.

## 2. Збірка з вихідного коду на macOS

Для збірки були встановлені необхідні інструменти та бібліотеки:

```bash
brew install autoconf automake libtool pkg-config boost sqlite berkeley-db@4
```

Після цього виконано підготовку системи збірки та конфігурацію проєкту:

```bash
cd bitcoin-src

./autogen.sh

BOOST_PREFIX=$(brew --prefix boost)
BDB_PREFIX=$(brew --prefix berkeley-db@4)

./configure \
  --without-gui \
  --without-miniupnpc \
  --with-boost="$BOOST_PREFIX" \
  --with-boost-libdir="$BOOST_PREFIX/lib" \
  BDB_LIBS="-L$BDB_PREFIX/lib -ldb_cxx-4.8" \
  BDB_CFLAGS="-I$BDB_PREFIX/include"

make -j4
```

Перевірка зібраних виконуваних файлів:

```bash
./src/bitcoind -version
# Bitcoin Core version v0.21.0.0-95ea54ba08-dirty

./src/bitcoin-cli -version
# Bitcoin Core RPC client version v0.21.0.0-95ea54ba08-dirty
```

У демонстрації використовувалися локально зібрані бінарники `bitcoin-src/src/bitcoind` та `bitcoin-src/src/bitcoin-cli`, щоб не змішувати їх із уже встановленою в системі новішою версією Bitcoin Core.

## 3. Примітка щодо сумісності з сучасним macOS

Через сучасні версії macOS, Xcode та Boost для успішної збірки `v0.21.0` були внесені невеликі сумісні правки до таких файлів:

- `build-aux/m4/ax_boost_system.m4`
- `src/wallet/bdb.cpp`
- `src/wallet/walletutil.cpp`
- `src/wallet/test/init_test_fixture.cpp`
- `src/wallet/test/db_tests.cpp`

Саме тому у рядку версії є позначка `-dirty`.

## 4. Конфігурація ноди

Для лабораторної роботи було створено окремий datadir:
`/Users/admin/Desktop/Универ/Bitcoin/lab1/bitcoin-data-v021`

Файл конфігурації: `bitcoin-data-v021/bitcoin.conf`

```conf
rpcuser=labuser
rpcpassword=labpass123

[regtest]
# Network settings
txindex=1
server=1
rest=1
rpcport=38443
port=38444

# Miscellaneous
zmqpubrawblock=tcp://127.0.0.1:29332
zmqpubrawtx=tcp://127.0.0.1:29333
printtoconsole=1
```

## 5. Запуск у regtest та створення гаманця

```bash
./bitcoin-src/src/bitcoind \
  -datadir='/Users/admin/Desktop/Универ/Bitcoin/lab1/bitcoin-data-v021' \
  -regtest \
  -daemon

./bitcoin-src/src/bitcoin-cli \
  -regtest \
  -datadir='/Users/admin/Desktop/Универ/Bitcoin/lab1/bitcoin-data-v021' \
  createwallet "labwallet"
```

## 6. Генерація блоків та баланс

```bash
ADDR=$(./bitcoin-src/src/bitcoin-cli \
  -regtest \
  -datadir='/Users/admin/Desktop/Универ/Bitcoin/lab1/bitcoin-data-v021' \
  -rpcwallet=labwallet \
  getnewaddress)

./bitcoin-src/src/bitcoin-cli \
  -regtest \
  -datadir='/Users/admin/Desktop/Универ/Bitcoin/lab1/bitcoin-data-v021' \
  -rpcwallet=labwallet \
  generatetoaddress 101 "$ADDR"

./bitcoin-src/src/bitcoin-cli \
  -regtest \
  -datadir='/Users/admin/Desktop/Универ/Bitcoin/lab1/bitcoin-data-v021' \
  -rpcwallet=labwallet \
  getbalance
# 50.00000000
```

Деталізований баланс:

```bash
./bitcoin-src/src/bitcoin-cli \
  -regtest \
  -datadir='/Users/admin/Desktop/Универ/Bitcoin/lab1/bitcoin-data-v021' \
  -rpcwallet=labwallet \
  getbalances
```

Результат:
- trusted: `50.00000000`
- untrusted_pending: `0.00000000`
- immature: `5000.00000000`

## 7. Перегляд поточного ланцюга та coinbase-транзакції

```bash
./bitcoin-src/src/bitcoin-cli -regtest -datadir='/Users/admin/Desktop/Универ/Bitcoin/lab1/bitcoin-data-v021' getblockcount
# 101

./bitcoin-src/src/bitcoin-cli -regtest -datadir='/Users/admin/Desktop/Универ/Bitcoin/lab1/bitcoin-data-v021' getbestblockhash
# 1dbf51e978165bca8bb3aa80ef565ed33c293b3df8f1fcf9d67132dc8b790acd
```

Властивості найкращого блоку:
- hash: `1dbf51e978165bca8bb3aa80ef565ed33c293b3df8f1fcf9d67132dc8b790acd`
- height: `101`
- txid першої транзакції: `c44cffd38d7ec9fff2b18fe84cbd7b6ccc155e72566b44ce9b12e700e1eba766`
- time (Unix): `1775048428`
- time (локально): `2026-04-01 15:00:28 CEST`

Декодована coinbase-транзакція:
- txid: `c44cffd38d7ec9fff2b18fe84cbd7b6ccc155e72566b44ce9b12e700e1eba766`
- вихід `vout[0].value`: `50.00000000`
- адреса одержувача: `bcrt1qylczj4lwvpr3vl5wnlqgg53kneuyhzuslvzyhx`

Збережені артефакти:
- `generated-blocks-v021.json`
- `best-block-v021.json`
- `tx-raw-v021.hex`
- `tx-decoded-v021.json`

## 8. Відповіді на запитання для самостійного дослідження

1. Скільки блоків було згенеровано командою `generatetoaddress`?
Було згенеровано `101` блок.

2. Скільки нових біткоїнів було згенеровано цією командою?
Було згенеровано `5050 BTC`, оскільки в `regtest` винагорода кожного coinbase-блоку дорівнює `50 BTC`, а `101 × 50 = 5050`.

3. Чому баланс гаманця становить лише `50 BTC`?
Тому що coinbase-винагорода стає доступною для витрати лише після `100` підтверджень. Після генерації `101` блока spendable є тільки винагорода з найстарішого зрілого блока (`50 BTC`), а решта `5000 BTC` ще мають статус `immature`.

## 9. Команда для коректної зупинки ноди

```bash
./bitcoin-src/src/bitcoin-cli \
  -regtest \
  -datadir='/Users/admin/Desktop/Универ/Bitcoin/lab1/bitcoin-data-v021' \
  stop
```
