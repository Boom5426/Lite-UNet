# Lite-UNet-A-Lightweight-and-Efficient-Network-for-Cell-Localization
The code of paper: [Lite-UNet: A Lightweight and Efficient Network for Cell Localization](https://www.sciencedirect.com/science/article/pii/S0952197623018183?via%3Dihub)


Refer to [https://github.com/Boom5426/MHFAN/blob/main/Networks/UNet/Lite-UNet.py](https://github.com/Boom5426/MHFAN/blob/main/Networks/UNet/Lite-UNet.py)

## Abstruct:
Cell localization constitutes a fundamental research domain within the realm of pathology image analysis, with its core objective being the precise identification of cell spatial coordinates. The task has always involved the challenge of large color variations among cells, uneven distribution, and overlapping borders. Furthermore, in realistic cell localization scenarios, the existing state-of-the-art methods suffer from high computational costs and slow inference times, which severely reduce the efficiency of computer-assisted. To tackle the above issues, a lightweight and efficient cell localization model named Lite-UNet is proposed. Specifically, the Lite-UNet encompasses three pivotal modules. Firstly, we introduce a gradient aggregation module grounded in difference convolution. This module effectively mitigates the challenge posed by extensive color variations among cells by adeptly leveraging gradient information. Secondly, we propose an efficient plug-and-play graph correlation attention module, which optimizes the feature representation capabilities by encoding higher-order feature associations. Finally, we design a lightweight Ghost\_CBAM module that alleviates the difficulty of uneven cell distribution while forming the base module of the Lite-UNet. Extensive experiments show that our Lite-UNet is capable of locating cells in images quickly and accurately, thus further improving the efficiency of computer-assisted medicine.

## Overview:
![2](https://github.com/Boli-trainee/Lite-UNet/assets/83391363/98ba6c91-267b-4ad3-8059-11b9e2096781)


# Datasets
- Download all dataset from [Google-Drive](https://drive.google.com/drive/folders/1jlt9UtApF1GM28PjVwA933kfgbNSZD01?usp=drive_link)



# Reference
If you find this project is useful for your research, please cite:
```

@article{li2024lite,
  title={Lite-UNet: A lightweight and efficient network for cell localization},
  author={Li, Bo and Zhang, Yong and Ren, Yunhan and Zhang, Chengyang and Yin, Baocai},
  journal={Engineering Applications of Artificial Intelligence},
  volume={129},
  pages={107634},
  year={2024},
  publisher={Elsevier}
}

```


---

## MITNC-1.0 Scope

Original material in this repository authored by Bo Li (GitHub: `Boom5426`) and owned by him is licensed under [MITNC-1.0](LICENSE-MITNC). This grant is limited to material for which Bo Li holds the relevant copyright and authority to license it. It does not relicense upstream or third-party code, papers, datasets, figures, images, community contributions, or coauthor-owned material. Existing license files, notices, and third-party terms remain applicable to their respective materials; previously granted licenses are not revoked. See the linked license file for the repository-specific scope.
