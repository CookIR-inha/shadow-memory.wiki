# hash table에 저장할 구조체
이 중 필요한 것은 base, bound
```C
typedef struct {
  void* base;
  void* bound;  
  void* ptr;
  void* dummy;

#define __SOFTBOUNDMPX_METADATA_NUM_FIELDS 4
#define __BASE_INDEX 0
#define __BOUND_INDEX 1
#define __PTR_INDEX 2
} __softboundmpx_trie_entry_t;
```

# 메모리 영역 할당
mmap 하는 부분
```C
void * __softboundmpx_safe_mmap(void* addr, 
                                 size_t length, int prot, 
                                 int flags, int fd, 
                                 off_t offset){
  return mmap(addr, length, prot, flags, fd, offset);
}
```

entry 할당
```C
__WEAK_INLINE __softboundmpx_trie_entry_t* __softboundmpx_trie_allocate(){
  
  __softboundmpx_trie_entry_t* secondary_entry;
  size_t length = (__SOFTBOUNDMPX_TRIE_SECONDARY_TABLE_ENTRIES) * sizeof(__softboundmpx_trie_entry_t);
  secondary_entry = __softboundmpx_safe_mmap(0, length, PROT_READ| PROT_WRITE, 
					      SOFTBOUNDMPX_MMAP_FLAGS, -1, 0);
  return secondary_entry;
}
```