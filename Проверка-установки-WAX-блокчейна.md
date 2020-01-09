Чтобы проверить вашу установку, вы можете использовать **cleos** для вызова `get info` эндпойнт в Wax Blockchain API.

В командной строке введите следующее:

`cleos -u https://chain.wax.io get info`

Если [Блокчейн Инструменты](https://github.com/dapplicaio/waxio_document_russian/wiki/%D0%91%D0%BB%D0%BE%D0%BA%D1%87%D0%B5%D0%B9%D0%BD-%D0%98%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D1%8B) установлены успешно, этот эндпойнт будет возвращать различные сведения о WAX блокчейне, включая `chain_id`, производителя блока и самую последнюю высоту блока.

    {
      "server_version": "e5e98906",
      "chain_id": "1064487b3cd1a897xx99xx9xx9x999999999e2e152090f99c1d19d44e01aea5a4",
      "head_block_num": 2900516,
      "last_irreversible_block_num": 2900186,
      "last_irreversible_block_id": "002c40da7e2ab89cb4aeecc4184bcae11afc5988cbc1ca9854a6345e00dbb378",
      "head_block_id": "002c42243899fe4bbe3907f5675b7254519d28bd901d9fe5682be7ebc047d6b8",
      "head_block_time": "2019-07-11T16:04:44.500",
      "head_block_producer": "strongblock1",
      "virtual_block_cpu_limit": 500000000,
      "virtual_block_net_limit": 1048576000,
      "block_cpu_limit": 500000,
      "block_net_limit": 1048576,
      "server_version_string": "wax-1.6.1-1.0.0"
    }

## Что дальше?
***
[**Настройка локальной среды dApp**](https://github.com/dapplicaio/waxio_document_russian/wiki/%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D0%BB%D0%BE%D0%BA%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE%D0%B9-%D1%81%D1%80%D0%B5%D0%B4%D1%8B-dApp)
***

