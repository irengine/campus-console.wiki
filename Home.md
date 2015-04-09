    @Autowired
    private DataSource dataSource;
    
    @Autowired
    public void configureGlobal(AuthenticationManagerBuilder auth) throws Exception {
        //jdbc
    	auth.
    		jdbcAuthentication().dataSource(dataSource)
    			.usersByUsernameQuery("select code, password, enabled from ss_user where code=?")
    			.authoritiesByUsernameQuery("select code, 'CLIENT' from ss_user where code=?");
        //memory
        auth
            .inMemoryAuthentication()
                .withUser("test@taoware.com").password("password").roles("USER");
    }