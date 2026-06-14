# Dask 并行计算教程

[![nightly-build](https://github.com/ProjectPythia/dask-cookbook/actions/workflows/nightly-build.yaml/badge.svg)](https://github.com/ProjectPythia/dask-cookbook/actions/workflows/nightly-build.yaml)
[![Binder](https://binder.projectpythia.org/badge_logo.svg)](https://binder.projectpythia.org/v2/gh/ProjectPythia/dask-cookbook/main?labpath=notebooks)
[![DOI](https://zenodo.org/badge/610934658.svg)](https://zenodo.org/badge/latestdoi/610934658)

> **译者的话**
>
> 本仓库是 [Project Pythia / dask-cookbook](https://github.com/ProjectPythia/dask-cookbook) 的中文翻译版。原项目由 [Pythia](https://projectpythia.org/) 社区维护，是一套面向地球科学与大数据领域的 Python 实战教程。
>
> 翻译的目标是让国内的气象、地球科学、大数据领域的同学和研究者能够更方便地学习和使用 Dask 并行计算工具。教程中涉及的技术术语尽量保留英文原文，以方便与原始文档和代码对照。代码部分保持不变，仅对 Markdown 文本和注释进行了翻译。
>
> 本翻译基于 LLM 自动翻译 + 人工校对完成，如有不当之处欢迎提 Issue 或 PR。
>
> —— [longtsing](https://github.com/longtsing)

---

## 关于本教程

本教程提供了关于理解 Dask 基本概念和集合及其与 Xarray 集成的全面指南。Dask 是一个并行计算库，允许你将计算扩展到多个核心甚至集群，而 Xarray 是一个库，支持处理带标签的多维数组，专注于处理 netCDF 数据集。

### 学习动机

本仓库的动机是为任何希望学习 Dask 基本概念及其与 Xarray 集成的人提供一个清晰、简洁的资源。通过提供分步教程，帮助用户轻松理解并行计算和分布式数据处理的基本概念，以及如何使用 Dask 和 Dask+Xarray 在实践中应用这些概念。

## 原作者

Negin Sobhani, Brian Vanderwende, Deepak Cherian, Ben Kirk

### 贡献者

<a href="https://github.com/ProjectPythia/dask-cookbook/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=ProjectPythia/dask-cookbook" />
</a>

## 教程结构

### 基础概念

介绍 Dask 基本概念，包括 Dask arrays 和 Dask dataframes，以及它们与 NumPy 和 Pandas 中对应结构之间的关键差异。

### 高级主题

介绍分布式计算和 Dask+Xarray 集成，提供如何使用 Dask+Xarray 高效处理大型、带标签的多维数据集的示例，以及最佳实践。

## 如何运行

### 方式一：在线运行（推荐新手）

最简单的方式是通过 Binder 直接在浏览器中运行，无需安装任何软件：

1. 打开你感兴趣的 Notebook 页面
2. 点击页面右上角的 🚀 火箭图标
3. 选择 **"launch Binder"**
4. 等待环境加载完成后即可交互

> 如果你不熟悉 Jupyter Notebook 的操作，可以参考 [Jupyter 入门指南](https://foundations.projectpythia.org/foundations/getting-started-jupyter)。

### 方式二：本地运行

如果你想在本地机器上运行，请按以下步骤操作：

1. 克隆仓库

   ```bash
   git clone https://github.com/ProjectPythia/dask-cookbook.git
   cd dask-cookbook
   ```

2. 创建并激活 conda 环境

   ```bash
   conda env create -f environment.yml
   conda activate dask-cookbook
   ```

3. 启动 JupyterLab

   ```bash
   cd notebooks/
   jupyter lab
   ```

首次运行建议先浏览 [Pythia Foundations](https://foundations.projectpythia.org) 中的 Python 和 Jupyter 基础内容。
