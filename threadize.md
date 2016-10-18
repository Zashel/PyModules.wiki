#threadize

This decorator allows you to simplify the creation of a thread from a function. As easy as:

    @threadize
    def foo(bar):
        return some_stuff #maybe SPAM

Here is the code, if you like it:

    def threadize(function):
        '''
        Make a function run asyncronously in a parallel thread.
        '''
        def inner(*args, **kwargs):
            class ThreadDeco(Thread):
                def run(self):
                    function(*args, **kwargs)
            t = ThreadDeco()
            t.start()
            return t
        return inner
        _threadize.__name__ = function.__name__