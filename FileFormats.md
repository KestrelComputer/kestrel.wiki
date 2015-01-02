### Executable File, STS/1

Expressed in BNF-like form:

    executableFile = T_HUNK (codeHunk (relocHunk)*)+ T_END
    codeHunk       = T_CODE size size*byte
    relocHunk      = T_RELOC size size*offset
    size           = 2*byte
    offset         = 2*byte
    T_HUNK         = 880 ($70 $03)
    T_CODE         = 881 ($71 $03)
    T_RELOC        = 882 ($72 $03)
    T_END          = 883 ($73 $03)
