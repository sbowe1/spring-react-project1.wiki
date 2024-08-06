Welcome to the spring-react-project1 wiki!

## Contributing

Clone and pull the project down to your local machine.

`git clone git@github.com:sbowe1/spring-react-project1.git`

### Back end

Create local file, ~/.m2/settings.xml to house below snippet:

`<pluginGroups>
	<pluginGroup>io.spring.javaformat</pluginGroup>
</pluginGroups>`

From p1-backend directory, run the command below before commits:

`./mvnw spring-javaformat:apply`

### Front end

From the p1-frontend directory, install the front end dependencies to your local machine.

`cd p1-frontend`
`npm i`

Install Next.js’s recommended package manager, pnpm.

`npm i -g pnpm`

From the p1-frontend directory, start the front end web server and get developing.

`pnpm dev`