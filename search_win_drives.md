#search_win_drives

This function gives you the full path of a drive with a given folder or tree. Easy to use and create, you can find so many variants in the Internet. I find it very useful. Here is the initial code uploaded, if you want to copy-paste:

    class PathError(Exception):
        pass
    def search_win_drive(path):
        '''
        Searches for a drive in a windows machine given a path to 
        look for from root.
        Returns the full path with the given path or raises
        PathError if not found.
        '''
        drives = "DEFGHIJKLMNOPQRSTUVWXYZ"
        for drive in drives:
            full_path = r"{}:\{}".format(drive, path)
            if os.path.exists(full_path):
                return full_path
        else:
            raise PathError