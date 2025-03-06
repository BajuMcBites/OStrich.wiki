# The Structure of ramfs
```
RAMFS_SIGNITURE (0xf99482ea8f5ecce2) - uint64_t
number_of_files - uint64_t
files_list - ramfs_file[number_of_files]
files_data_bytes
```

## ramfs file struct
```
struct ramfs_file {
    name - char[16];
    size_of_file - long
    offset_from_start (start being the end of the last file_struct)
}
```

## Kernel interface
```
int get_ramfs_index(char* file_name);
uint64_t ramfs_size(int file_index);
int ramfs_read(void *buffer, uint64_t offset, uint64_t nbytes, int file_index);
```
