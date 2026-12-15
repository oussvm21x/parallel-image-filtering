# Parallel image filtering in C

Several local clients can submit images to a single Linux server. Each client sends a file path and a filter number, then receives the processed pixels through its own named pipe. This keeps the queue entry small even for large images. The trade-off is that the server must be able to read each input file.

## Run a first request

On Debian or Ubuntu, install GCC, Make and the zlib headers. The demonstration also uses ImageMagick 6 to generate a known input and inspect the output.

```sh
sudo apt-get install build-essential zlib1g-dev imagemagick
make
./server 5
```

The argument is the number of pending requests the queue can hold. Wait for the server to announce that it is ready. In a second terminal at the repository root, run the following in a fresh checkout.

```sh
convert -size 16x16 xc:red BMP3:input.bmp
./client "$PWD/input.bmp" 2
convert output_*.bmp -format "%[pixel:p{0,0}]" info:
```

The negative of red is cyan. Expect the first pixel to read `srgb(0,255,255)`. The client prints the filename it wrote in its current directory, such as `output_1948.bmp`. Use that exact filename instead of the wildcard if you have several outputs. This manual check covers a single pixel and one request. There is no automated test suite.

For your own file, run `./client /absolute/path/to/image.png 1`. Use **1** for grayscale, **2** for negative or **3** for sepia. Start with a 24-bit BMP or an 8-bit-per-channel RGB PNG. The [format dispatcher](src/image/image_io.c) expects lowercase extensions. Paths longer than 255 bytes are truncated. Relative paths resolve in the server's working directory.

After all clients finish, press Ctrl+C in the server terminal to release the IPC resources. Run `make clean` to remove build products.

## How a request moves through the system

1. The [client](src/client/main.c) creates `/tmp/fifo_rep_<PID>`. It waits for a free slot, takes the queue lock and writes its PID, path and filter into a circular buffer in POSIX shared memory. It then releases the lock and signals that work is available.
2. The [server](src/server/main.c) copies the request out under the lock, releases the slot and forks a child. Other clients can enqueue work while that child processes the image.
3. The [worker](src/workers/worker_core.c) loads the file. The [filters](src/image/filters) split rows across four POSIX threads, with the final thread handling the remainder.
4. The worker writes width, height, channel count and pixel data including row padding to the FIFO. The client saves the result with the input extension and removes its FIFO.

## Limits and next tests

- Use one server on a trusted local machine. IPC names are shared, and the worker opens paths supplied by clients. On a load failure or unknown filter the worker signals the client with SIGTERM.
- The queue bounds pending work. Active workers can keep growing because the server frees each slot before it forks. A useful experiment would compare the current design with a fixed worker pool under identical loads, recording peak process count and completion times.
- Add pixel comparisons for odd image widths, heights below four rows and PNG round trips. Test concurrent clients with a one-slot queue and a timeout to catch hangs.
