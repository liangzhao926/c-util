#include <stdio.h>
#include <stdint.h>
#include <stdlib.h>
#include <stdatomic.h>
#include <sys/mman.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <unistd.h>

// Macros for atomic bit operations using C11 stdatomic primitives
#define SET_BIT_ATOMIC(array, index)   \
    (atomic_fetch_or(&(array)[(index) / 64], ((uint64_t)1 << ((index) % 64))))

#define CLEAR_BIT_ATOMIC(array, index) \
    (atomic_fetch_and(&(array)[(index) / 64], ~((uint64_t)1 << ((index) % 64))))

#define TEST_BIT_ATOMIC(array, index)  \
    ((atomic_load(&(array)[(index) / 64]) & ((uint64_t)1 << ((index) % 64))) != 0)

#define SHM_NAME "/my_shared_bitmap"

int main() {
    uint64_t total_entries = 16000000;
    uint64_t array_size = (total_entries + 63) / 64; 
    size_t shm_size = array_size * sizeof(_Atomic uint64_t);

    // 1. Create or open the shared memory object
    int shm_fd = shm_open(SHM_NAME, O_CREAT | O_RDWR, 0666);
    if (shm_fd == -1) {
        perror("shm_open failed");
        return 1;
    }

    // 2. Configure the size of the shared memory segment
    if (ftruncate(shm_fd, shm_size) == -1) {
        perror("ftruncate failed");
        close(shm_fd);
        shm_unlink(SHM_NAME);
        return 1;
    }

    // 3. Map the shared memory object into our process address space
    _Atomic uint64_t *bitmap = (_Atomic uint64_t *)mmap(
        NULL, 
        shm_size, 
        PROT_READ | PROT_WRITE, 
        MAP_SHARED, 
        shm_fd, 
        0
    );

    if (bitmap == MAP_FAILED) {
        perror("mmap failed");
        close(shm_fd);
        shm_unlink(SHM_NAME);
        return 1;
    }

    // Close the file descriptor, as it's no longer needed after mapping
    close(shm_fd);

    // --- Usage Examples ---

    uint64_t target_index = 14500200;

    // Atomically set a bit
    SET_BIT_ATOMIC(bitmap, target_index);

    // Read the bit atomically
    if (TEST_BIT_ATOMIC(bitmap, target_index)) {
        printf("Process %d: Entry %llu is set!\n", getpid(), (unsigned long long)target_index);
    }

    // Atomically clear a bit
    CLEAR_BIT_ATOMIC(bitmap, target_index);

    if (!TEST_BIT_ATOMIC(bitmap, target_index)) {
        printf("Process %d: Entry %llu cleared successfully!\n", getpid(), (unsigned long long)target_index);
    }

    // 4. Clean up memory mappings before exiting
    munmap(bitmap, shm_size);

    // Unlinking removes the shared memory file from /dev/shm
    // Only call this once all cooperating processes are finished with it
    shm_unlink(SHM_NAME);

    return 0;
}
