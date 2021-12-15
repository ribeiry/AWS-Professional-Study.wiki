### Network Access Control List (NACL)
## Ephemeral ports

O client que inicia a requisição escolhe o range de porta ephemeral. O range varia dependendo do Sistema Operacional do client :

   * Many Linux kernels (including the Amazon Linux kernel) use ports 32768-61000.

   * Requests originating from Elastic Load Balancing use ports 1024-65535.

   * Windows operating systems through Windows Server 2003 use ports 1025-5000.

   * Windows Server 2008 and later versions use ports 49152-65535.

   * A NAT gateway uses ports 1024-65535.

   * AWS Lambda functions use ports 1024-65535.