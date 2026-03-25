# embeddedTS Linux LTS Repository

Here we maintain LTS Linux kernel support for many of our platforms. Each other branch in this repository is a copy of the branch in the upstream kernel with patches applied on top where necessary to support devices. Additionally, as we do tested builds, these are tagged here.

As part of our life cycle policy, we strive to provide both a locked-in stock image on every shipped device (once it reaches the Fully Developed Product stage) as well as provide software updates through the lifetime of the product. This repository houses our maintained LTS kernels. See our [Product Life cycle Policy](https://www.embeddedts.com/about/product-lifecycle) as well as our [Board Support Software](https://www.embeddedts.com/software) pages for more information on these.

See your device's respective [product manual](https://docs.embeddedts.com/) for information on how to build its stock kernel and any LTS kernels or distributions that are supported.

## Platforms currently supported by this repository

|Platform|linux-4.9.y<sup>3</sup>|linux-5.10.y|linux-6.6.y|linux-6.18.y|
|--------|-----------|------------|-----------|------------|
| [TS-4100](https://www.embeddedts.com/products/TS-4100) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| [TS-4900](https://www.embeddedts.com/products/TS-4900) | :heavy_check_mark:<sup>1</sup> | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| [TS-7100-Z](https://www.embeddedts.com/products/TS-7100-Z) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| [TS-7180](https://www.embeddedts.com/products/TS-7180) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| [TS-7250-V3](https://www.embeddedts.com/products/TS-7250-V3) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| [TS-7400-V2](https://www.embeddedts.com/products/TS-7400-V2) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| [TS-7553-V2](https://www.embeddedts.com/products/TS-7553-V2) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| [TS-7670](https://www.embeddedts.com/products/TS-7670) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| [TS-7680](https://www.embeddedts.com/products/TS-7680) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| [TS-7800-V2](https://www.embeddedts.com/products/TS-7800-V2) | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| [TS-7970](https://www.embeddedts.com/products/TS-7970) | :x:<sup>2</sup> | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| [TS-8551-4100](https://www.embeddedts.com/products/TS-8551-4100) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| [TS-8820-4100](https://www.embeddedts.com/products/TS-8820-4100) | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| [TS-TPC-7990](https://www.embeddedts.com/products/TS-TPC-7990) | :x:<sup>2</sup> | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| [TS-TPC-8390-4900](https://www.embeddedts.com/products/TS-TPC-8390-4900) | :x:<sup>2</sup> | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| [TS-TPC-8950-4900](https://www.embeddedts.com/products/TS-TPC-8950-4900) | :x:<sup>2</sup> | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |

1: Supported by upstream device-tree, may not support all features. Our official support for TS-4900 platforms with a 4.9 kernel is available here: https://github.com/embeddedTS/linux-tsimx/<br>
2: Our official support for this platform with a 4.9 kernel is available here: https://github.com/embeddedTS/linux-tsimx/<br>
3: This kernel release is EOL upstream; we will continue to support our devices in this branch with bug fixes but we recommend moving to a newer and currently supported LTS release. See the current Linux kernel releases: https://www.kernel.org/category/releases.html
