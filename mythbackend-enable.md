All the options to use as a backend is already included.

 -Go to:
    <code>/usr/lib/systemd/system</code>
   - For mysql(mariadb), mythbackend

   In the [install] section: remove the commenting for 'multi-user.target' so that it reflects as: 
<code>
[Install]
WantedBy=multi-user.target 
</code>
