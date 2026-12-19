# NVIDIA GPU

- ホストのGPUとドライバ、利用するフレームワークの対応Python・配布ビルドを確認する。コンテナではGPUを渡せる実行環境も確認する。ローカルのみならDocker設定は不要。
- フレームワークが必要なランタイムを同梱する場合はPythonベースも選べる。CUDAライブラリが別途必要ならnvidia/cudaのruntime系、CUDA拡張をコンパイルするならdevel系を検討する。必要なcuDNN、OS、アーキテクチャを確認し、実在する完全なタグを <cuda-tag> に入れる。
- PyTorchは対象バージョンの公式インストール案内とドライバの対応表を確認する。専用indexが必要ならpyproject.tomlの [[tool.uv.index]] に explicit = true を設定し、[tool.uv.sources] で対象パッケージだけに割り当てる。イメージのタグだけから配布URLを推測しない。
- Docker単体は `docker run --rm --gpus all <image> nvidia-smi`、Dev ContainerはrunArgsに `["--gpus", "all"]` を追加して確認する。割り当て指定があれば従う。共有メモリはデータローダーなどで必要な場合のみ `--shm-size=8gb` 等を追加する。
- PyTorchを使う場合は実行先で `python -c "import torch; assert torch.cuda.is_available(); print(torch.ones(1, device='cuda'))"` を試す。GPU実機で未検証の場合は明示する。
