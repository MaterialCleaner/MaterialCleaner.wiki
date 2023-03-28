Provide hooks for the Cleaner service, so that the Cleaner has enough capabilities to provide better services. Specifically, it has the following features:

1. Detect the creation and destruction of processes.

1. Block the process from starting until mount complete to ensure that the storage redirect has taken effect when apps start.

1. Data source of file system record.

1. Update the media store in time to solve the problem that the redirected file cannot be found by apps using the media store.
