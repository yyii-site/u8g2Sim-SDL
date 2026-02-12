## 简介

linux 系统下使用 cmake 组织项目，实现 u8g2 在 SDL 中模拟运行。

原则是尽量少的改动和尽量简单的实现。 本项目仅在 u8g2 的基础上增加一个 CMakeLists.txt 和 main.c 文件。并且 mainc.c 文件还是 u8g2 自带的例程（u8g2/sys/sdl/text_ful_buffer/main.c）。另外需要修改一下 `u8g_sdl_set_pixel` 函数。


## 操作

请提前安装 SDL2 库，CMakeLists.txt 通过 `find_package(SDL2 REQUIRED)` 来使用 sdl2 库。

1. 项目结构

已将 u8g2 加入到本项目的 git 子模块，可在 clone 后使用 `git submodule init` 指令下载 u8g2。或者手动下载后解压到项目根目录。

```bash
u8g2Sim-SDL
├── CMakeLists.txt
├── main.c
├── README.md
└── u8g2
    ├── ChangeLog
    ├── CMakeLists.txt
    ├── component.mk
    ├── cppsrc
    ├── csrc
    ├── doc
    ├── LICENSE
    ├── pkg
    ├── README.md
    ├── SConscript
    ├── sys
    └── tools

```

2. 修改文件

软件运行需依赖 `u8g2/sys/sdl/common/` 目录下的 `u8x8_d_sdl_128x64.c` 和 `u8x8_sdl_key.c` 文件。

但是实际运行的时候发现在128x64的分辨率下会出现图像错位的问题（逐行累积偏移，并且有内存问题），在256x128的分辨率下则可以正常显示。gemini 给出的解决方法是修改 `u8x8_d_sdl_128x64.c` 中的 `static void u8g_sdl_set_pixel(int x, int y, int idx)` 函数，测试可正常运行。

```c
static void u8g_sdl_set_pixel(int x, int y, int idx)
{
  if ( y >= u8g_sdl_height || y < 0 || x >= u8g_sdl_width || x < 0 )
    return;

  #ifndef NO_SDL
  // 关键点 1: 使用 SDL 纹理/表面的 pitch (每行实际字节数)
  int pitch = u8g_sdl_screen->pitch;
  int bpp = u8g_sdl_screen->format->BytesPerPixel;
  uint32_t pixel_color = u8g_sdl_color[idx];

  for(int i = 0; i < u8g_sdl_multiple; i++ )
  {
    for(int j = 0; j < u8g_sdl_multiple; j++ )
    {
      // 计算缩放后的实际坐标
      int screen_x = x * u8g_sdl_multiple + j;
      int screen_y = y * u8g_sdl_multiple + i;

      // 关键点 2: 严格根据 pitch 计算偏移，避免逐行错位
      uint8_t *p = (uint8_t *)u8g_sdl_screen->pixels + screen_y * pitch + screen_x * bpp;

      // 关键点 3: 根据实际 BPP 写入数据，防止越界损坏堆内存
      if (bpp == 4) {
        *(uint32_t *)p = pixel_color;
      } else if (bpp == 1) {
        *p = (uint8_t)idx;
      }
      // 可以根据需要添加 bpp == 2 的处理
    }
  }
  #endif
}
```

3. 编译运行（命令行）

```bash
cd u8g2Sim-SDL
mkdir build
cd build
cmake ..
make
./u8g2sim
```

4. 编译运行（VSCode）

因为 VSCode 自带的 Debug 插件需要另外设置，所以我们没有采用这种方式。

使用 VSCode 打开项目文件夹，点击 CMake 插件。然后在PROJECT STATUS 栏中点击 Debug 进行调试，点击 Lauch 直接运行。 