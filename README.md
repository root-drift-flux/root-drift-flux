```c
struct dev {
    const char *handle;
    const char *studying;
    const char *langs[4];
    const char *tools[4];
    const char *into[8];
    const char *building[4];
    const char *site;
};

const struct dev wyatt = {
    .handle   = "root-drift-flux",
    .studying = "cybersecurity",
    .langs    = { "C", "Rust" },
    .tools    = { "Linux", "Ghidra", "SDR" },
    .into     = {
        "reverse engineering",      /* firmware, x86/ARM */
        "linux internals",          /* custom kernels, alternative init */
        "systems programming",
        "rf and signal analysis",
        "self-hosting",
    },
    .building = {
        "scx_cages",                /* core-isolating sched-ext scheduler */
        "data structures, allocators, and a shell",
    },
    .site     = "https://runsonmy.computer",
};
```

[scx_cages](https://github.com/root-drift-flux/scx_cages) · [runsonmy.computer](https://runsonmy.computer)
