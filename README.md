# ✨ SparkTorrent - 4GZLYNZ ✨

![SparkTorrent Banner](https://img.shields.io/badge/SparkTorrent-Decentralized%20Content%20Hub-blueviolet?style=for-the-badge&logo=internet-archive)
![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen?style=for-the-badge&logo=github)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge&logo=opensourceinitiative)
![Rails Version](https://img.shields.io/badge/Rails-7.1.x-red?style=for-the-badge&logo=rubyonrails)
![Ruby Version](https://img.shields.io/badge/Ruby-3.2.x-red?style=for-the-badge&logo=ruby)
![Contributors](https://img.shields.io/github/contributors/SparkTorrent/4GZLYNZ?color=orange&style=for-the-badge)

Welcome to the future of content sharing. Welcome to SparkTorrent - 4GZLYNZ.

---

## 🚀 Table of Contents

*   [About the Project](#about-the-project)
    *   [What is SparkTorrent?](#what-is-sparktorrent)
    *   [The 4GZLYNZ Initiative](#the-4gzlynz-initiative)
    *   [Our Vision](#our-vision)
*   [Key Features](#key-features)
*   [Technologies Used](#technologies-used)
*   [Installation](#installation)
    *   [Prerequisites](#prerequisites)
    *   [Local Setup (macOS/Linux)](#local-setup-macoslinux)
    *   [Docker Setup (Recommended)](#docker-setup-recommended)
*   [Usage](#usage)
    *   [Accessing the Web Interface](#accessing-the-web-interface)
    *   [Core Functionality](#core-functionality)
    *   [Admin Panel](#admin-panel)
*   [Project Status](#project-status)
*   [Roadmap & Future Enhancements](#roadmap--future-enhancements)
*   [Contributing](#contributing)
    *   [How to Contribute](#how-to-contribute)
    *   [Local Development Workflow](#local-development-workflow)
    *   [Testing Guidelines](#testing-guidelines)
    *   [Pull Request Process](#pull-request-process)
    *   [Code of Conduct](#code-of-conduct)
*   [Testing](#testing)
*   [Deployment](#deployment)
*   [Licensing](#licensing)
*   [Acknowledgements](#acknowledgements)
*   [Contact](#contact)

---

## 🌌 About the Project

In an increasingly centralized digital landscape, the freedom to share and access content without fear of censorship, throttling, or opaque data practices is paramount. SparkTorrent - 4GZLYNZ emerges as a beacon of decentralization, designed to empower users and revolutionize the way digital content is discovered, distributed, and consumed.

### What is SparkTorrent?

SparkTorrent is not just another torrent tracker; it's a comprehensive, community-driven platform built on modern web technologies and a pioneering decentralized architecture. It aims to provide a robust, resilient, and high-performance ecosystem for sharing all forms of digital content – from open-source software and creative commons media to educational resources and independent art. We prioritize user privacy, data integrity, and lightning-fast delivery speeds.

Our platform provides:

*   **A powerful search and discovery engine** to find content easily.
*   **Intuitive upload and management tools** for content creators.
*   **Social and community features** to foster interaction and collaboration.
*   **Robust security and privacy mechanisms** to protect user data and activity.

### The 4GZLYNZ Initiative

"4GZLYNZ" is more than just a code; it represents the **Fourth Generation Zero-Latency Yield Network Zone**. It's the internal codename for SparkTorrent's cutting-edge distributed ledger and content addressing system that forms the backbone of our decentralized network. This initiative is focused on:

1.  **Immutable Content Addressing:** Utilizing a custom, lightweight blockchain (or a DLT-inspired structure) to register and verify content hashes (`.torrent` metadata), ensuring that once content is published, its metadata cannot be tampered with. This enhances trust and prevents malicious alterations.
2.  **Reputation and Seeding Incentives:** Implementing a decentralized reputation system that rewards generous seeders and active community members, thereby improving network health and download speeds. This system leverages cryptographic proofs of contribution to distribute "Spark Tokens" (conceptual, not a real cryptocurrency for now) or reputation points.
3.  **Enhanced Tracker Resilience:** By distributing tracker metadata across multiple nodes within the 4GZLYNZ, we achieve unprecedented resilience against single points of failure, making the network virtually uncensorable and highly available.
4.  **Content Authenticity Verification:** Users can cryptographically verify the integrity and origin of content against its immutable 4GZLYNZ record, drastically reducing the risk of malware or corrupted files.

The 4GZLYNZ layer is what truly differentiates SparkTorrent, transforming a traditional torrent site into a robust, future-proof, and trust-minimized content distribution network.

### Our Vision

To build the most resilient, fastest, and most user-centric decentralized content sharing platform in the world. We envision a digital commons where information flows freely, creators are recognized, and privacy is a fundamental right, not a feature. SparkTorrent - 4GZLYNZ is our commitment to this vision.

---

## 🌟 Key Features

SparkTorrent - 4GZLYNZ boasts a rich set of features designed for both power users and casual browsers:

*   **Decentralized Indexing & Tracking (powered by 4GZLYNZ):**
    *   Content metadata (`.torrent` files) are registered on the 4GZLYNZ distributed ledger, ensuring immutability and verifiable authenticity.
    *   Hybrid tracker architecture leveraging traditional methods alongside 4GZLYNZ for enhanced resilience and speed.
*   **Blazing Fast Performance:**
    *   Optimized backend (Ruby on Rails with Redis caching, Sidekiq for background jobs) and a performant frontend.
    *   Leverages the aggregate bandwidth of seeders across the 4GZLYNZ for faster downloads.
*   **Advanced Content Discovery:**
    *   Powerful full-text search with customizable filters (categories, tags, uploaders, size, date).
    *   Curated categories and dynamic tagging system for better organization.
    *   User-driven recommendations based on viewing/downloading history (opt-in privacy preserving).
*   **Robust User Accounts & Profiles:**
    *   Secure user authentication with multi-factor authentication (MFA) support.
    *   Detailed user profiles showcasing upload history, download statistics, reputation score (from 4GZLYNZ), and community contributions.
    *   Customizable privacy settings for profiles and activity.
*   **Community & Social Engagement:**
    *   Integrated commenting system for discussion on individual torrents.
    *   Ratings and review system to help users identify quality content.
    *   Private messaging between users.
    *   Forum/discussion boards for broader community interaction.
    *   News and announcement system.
*   **Secure & Private by Design:**
    *   HTTPS-only communication.
    *   Optional VPN/Proxy integration guides and support within the platform.
    *   Data minimization principles applied to user information.
    *   Content hashing and cryptographic verification through 4GZLYNZ.
*   **Intuitive Upload & Management:**
    *   Easy-to-use torrent upload form with extensive metadata fields.
    *   Personalized dashboard to manage uploaded torrents, monitor seeding activity, and track statistics.
    *   Draft mode for uploads and version control for content updates.
*   **Modern & Responsive UI/UX:**
    *   Clean, accessible, and highly responsive design built with Tailwind CSS and Stimulus.js.
    *   Dark mode/light mode themes.
*   **API-First Approach:**
    *   A comprehensive RESTful API for developers to build third-party clients, integrations, and automation tools.
    *   Webhooks for real-time notifications.
*   **Comprehensive Administration & Moderation:**
    *   Powerful admin panel for managing users, content, categories, and site settings.
    *   Sophisticated reporting system for identifying and addressing abuse or malicious content.
    *   Audit logs for all administrative actions.

---

## 🛠️ Technologies Used

SparkTorrent - 4GZLYNZ is built with a modern, robust, and scalable tech stack:

*   **Backend Framework:** Ruby on Rails (v7.1.x)
    *   **Programming Language:** Ruby (v3.2.x)
    *   **Database:** PostgreSQL (v14.x)
    *   **Background Jobs:** Redis (v6.x/7.x) with Sidekiq (v7.x)
    *   **Caching:** Redis
    *   **Search:** PostgreSQL `pg_search` or ElasticSearch/OpenSearch (future consideration for scale)
    *   **File Storage:** Active Storage (Local, S3, MinIO, etc.)
    *   **Authentication:** Devise
    *   **Authorization:** Pundit
*   **Frontend:**
    *   **JavaScript Framework:** Stimulus.js (part of Rails ecosystem)
    *   **CSS Framework:** Tailwind CSS (v3.x) with PostCSS
    *   **Asset Bundling:** Webpacker (v6.x)
    *   **HTML Templating:** ERB
*   **4GZLYNZ Decentralization Layer (Conceptual/Internal):**
    *   Custom Ruby modules for interacting with a distributed hash table (DHT) and a lightweight, private DLT (e.g., using `ruby-leveldb` or `ruby-ethereum` for inspiration).
    *   LibP2P/IPFS concepts for peer discovery and content addressing.
*   **Development & Operations (DevOps):**
    *   **Containerization:** Docker & Docker Compose
    *   **Testing:** RSpec, Capybara, FactoryBot
    *   **Code Quality:** RuboCop, Brakeman
    *   **Version Control:** Git
    *   **Deployment (Examples):** Heroku, AWS EC2, DigitalOcean

---

## ⬇️ Installation

### Prerequisites

Before you begin, ensure you have the following installed on your development machine:

*   **Git:** For cloning the repository.
*   **Ruby (v3.2.x):** We recommend using `rbenv` or `RVM` for managing Ruby versions.
    *   `rbenv install 3.2.2`
    *   `rbenv global 3.2.2`
*   **Bundler:** Ruby's package manager.
    *   `gem install bundler`
*   **Node.js (LTS):** Required for Webpacker and JavaScript dependencies.
    *   `brew install node` (macOS) or refer to Node.js official site.
*   **Yarn:** JavaScript package manager.
    *   `npm install --global yarn`
*   **PostgreSQL (v14.x):** The database server.
    *   `brew install postgresql` (macOS)
    *   `sudo apt-get install postgresql` (Debian/Ubuntu)
*   **Redis (v6.x/7.x):** For caching and background jobs.
    *   `brew install redis` (macOS)
    *   `sudo apt-get install redis-server` (Debian/Ubuntu)

### Local Setup (macOS/Linux)

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/SparkTorrent/4GZLYNZ.git
    cd 4GZLYNZ
    ```

2.  **Install Ruby dependencies:**
    ```bash
    bundle install
    ```

3.  **Install JavaScript dependencies:**
    ```bash
    yarn install
    ```

4.  **Configure your database:**
    *   Ensure your PostgreSQL server is running.
    *   Create a PostgreSQL user for the application (e.g., `sparktorrent`) or configure `config/database.yml` to use your local user.
    *   Example `database.yml` configuration:
        ```yaml
        development:
          adapter: postgresql
          encoding: unicode
          database: sparktorrent_development
          pool: 5
          username: <%= ENV['DATABASE_USER'] || 'your_username' %>
          password: <%= ENV['DATABASE_PASSWORD'] || 'your_password' %>
          host: localhost

        test:
          adapter: postgresql
          encoding: unicode
          database: sparktorrent_test
          pool: 5
          username: <%= ENV['DATABASE_USER'] || 'your_username' %>
          password: <%= ENV['DATABASE_PASSWORD'] || 'your_password' %>
          host: localhost
        ```
    *   Create the databases and run migrations:
        ```bash
        rails db:create
        rails db:migrate
        ```
    *   (Optional) Seed the database with some initial data:
        ```bash
        rails db:seed
        ```

5.  **Prepare your environment variables:**
    *   Create a `.env` file in the root directory. At a minimum, you might need a `SECRET_KEY_BASE`.
    *   Generate a `SECRET_KEY_BASE`:
        ```bash
        rails secret
        ```
    *   Add it to your `.env` file:
        ```
        SECRET_KEY_BASE=<generated_key>
        REDIS_URL=redis://localhost:6379/1
        ```

6.  **Start Redis:**
    ```bash
    redis-server
    ```

7.  **Start the Rails server:**
    ```bash
    rails s
    ```

8.  **Start the Sidekiq background processor (in a separate terminal):**
    ```bash
    bundle exec sidekiq -C config/sidekiq.yml
    ```

9.  **Start the Webpack dev server (in yet another separate terminal for active frontend development):**
    ```bash
    bin/webpack-dev-server
    ```
    *   For production-like asset compilation, you can run `bin/rails assets:precompile` once.

Your SparkTorrent - 4GZLYNZ application should now be running!

### Docker Setup (Recommended)

For a more consistent and isolated development environment, Docker is highly recommended.

1.  **Ensure Docker and Docker Compose are installed:**
    *   [Docker Desktop](https://www.docker.com/products/docker-desktop) (for macOS/Windows)
    *   [Docker Engine & Compose](https://docs.docker.com/engine/install/) (for Linux)

2.  **Build the Docker images:**
    ```bash
    docker-compose build
    ```

3.  **Start the services (web, database, redis, sidekiq):**
    ```bash
    docker-compose up -d
    ```
    (The `-d` flag runs them in detached mode)

4.  **Prepare the database (run migrations):**
    ```bash
    docker-compose run web rails db:create db:migrate
    ```
    (Optional) Seed the database:
    ```bash
    docker-compose run web rails db:seed
    ```

5.  **Access the application:**
    *   The web server will be running at `http://localhost:3000`.

6.  **Stop the services:**
    ```bash
    docker-compose down
    ```

---

## 🧑‍💻 Usage

### Accessing the Web Interface

Once the server is running (either locally or via Docker), open your web browser and navigate to:

`http://localhost:3000`

You will be greeted by the SparkTorrent - 4GZLYNZ homepage.

### Core Functionality

*   **Registration/Login:** Create an account or log in to unlock full site features.
*   **Browse/Search:** Use the navigation bar and search field to explore content.
*   **Upload:** If you have permission, use the "Upload Torrent" button to add new content to the network. Fill in the details, attach your `.torrent` file, and share it with the community.
*   **Download:** Click on a torrent's page, then click the "Download .torrent" button to get the metadata file. Use your preferred BitTorrent client to start the download.
*   **Community:** Engage in comments, rate content, and interact with other users.

### Admin Panel

For administrative tasks, a powerful admin panel is available. You will need to create an admin user:

1.  Open a Rails console:
    ```bash
    # Local
    rails c
    # Docker
    docker-compose run web rails c
    ```
2.  Find an existing user or create a new one, then assign them an admin role:
    ```ruby
    user = User.find_by(email: "admin@example.com") || User.create!(email: "admin@example.com", password: "password", password_confirmation: "password")
    user.update(role: :admin) # Assuming a 'role' attribute on your User model
    puts "Admin user created/updated: #{user.email}"
    ```
3.  Log in with the admin user credentials.
4.  Navigate to `/admin` (or the configured path, typically using a gem like ActiveAdmin or RailsAdmin, though a custom admin might be built for tighter integration).

---

## 🚧 Project Status

SparkTorrent - 4GZLYNZ is currently in **Beta Phase**.

*   **Core Functionality:** User registration, authentication, torrent upload, download, search, and basic community features are stable and fully operational.
*   **4GZLYNZ Layer:** The initial framework for immutable content addressing and distributed metadata management is implemented and undergoing rigorous testing. The reputation system and advanced incentive mechanisms are under active development.
*   **UI/UX:** The interface is generally responsive and user-friendly, with continuous improvements based on user feedback.
*   **Performance:** The platform is optimized for performance, but we are continuously benchmarking and refining it for massive scale.

We welcome feedback, bug reports, and contributions to help us mature the platform!

---

## 🛣️ Roadmap & Future Enhancements

Our vision for SparkTorrent - 4GZLYNZ is ambitious and ever-evolving. Here's a glimpse into what's coming:

### Short-Term (Next 3-6 Months)

*   **Enhanced 4GZLYNZ Reputation System:** Fully implement and launch the decentralized reputation system to incentivize seeding and combat leeching, potentially integrating with a proof-of-seed mechanism.
*   **Advanced Search & Filtering:** Introduce more nuanced filters, AI-powered content recommendations, and personalized discovery feeds.
*   **Internal Messaging & Notifications:** Expand private messaging capabilities and implement a comprehensive notification system for new replies, updates, etc.
*   **API v1 Stabilization:** Complete and stabilize the public-facing RESTful API for external developers.
*   **User Guides & Documentation:** Comprehensive guides for uploading, downloading, and contributing to the network.
*   **Optimized Mobile Experience:** Further refinements to the responsive design for an even smoother experience on all devices.

### Mid-Term (6-12 Months)

*   **Dedicated Desktop Client (SparkClient):** Develop a lightweight, cross-platform desktop application to streamline torrent management, integrate with 4GZLYNZ directly, and provide advanced seeding controls.
*   **Decentralized Content Hashing & Verification Tools:** Command-line tools and browser extensions to easily verify content against 4GZLYNZ records before or after download.
*   **Federated Search:** Explore integration with other decentralized content networks or DHTs to expand content discoverability.
*   **Advanced Moderation Tools:** Machine learning-assisted content classification and abuse detection for faster and more efficient moderation.
*   **Theming & Customization:** Allow users to personalize their UI experience with custom themes.

### Long-Term (12+ Months)

*   **Integrated Streaming/Preview:** Implement secure, privacy-preserving in-browser streaming or preview functionality for certain media types.
*   **Content Monetization (Optional & Decentralized):** Explore ethical, privacy-respecting ways for content creators to receive support for their work, possibly using a decentralized micro-payment system.
*   **Interoperability with Web3/DLT Ecosystems:** Deeper integration with broader decentralized web technologies, potentially exploring options for tokenized incentives if a real economic layer is introduced.
*   **P2P Communication Layer for 4GZLYNZ:** Move beyond traditional client-tracker communication, leveraging a full P2P gossip protocol for metadata distribution.
*   **Global Node Network:** Establish and encourage a distributed network of 4GZLYNZ nodes for maximum resilience and speed worldwide.

---

## 🤝 Contributing

We warmly welcome contributions of all kinds! Whether it's reporting bugs, suggesting features, improving documentation, or submitting code, your efforts help make SparkTorrent - 4GZLYNZ better for everyone.

### How to Contribute

1.  **Report Bugs:** If you find a bug, please open an issue on our [GitHub Issues page](https://github.com/SparkTorrent/4GZLYNZ/issues) with a detailed description of the problem, steps to reproduce, and your environment.
2.  **Suggest Features:** Have an idea for a new feature or improvement? Open an issue marked as a `[Feature Request]` and describe your idea and its potential benefits.
3.  **Improve Documentation:** Good documentation is vital. If you find areas that can be clarified or expanded, please submit a pull request or open an issue.
4.  **Write Code:** This is where the magic happens! See the "Local Development Workflow" section below.

### Local Development Workflow

1.  **Fork the Repository:** Start by forking the [SparkTorrent/4GZLYNZ](https://github.com/SparkTorrent/4GZLYNZ) repository on GitHub.
2.  **Clone Your Fork:**
    ```bash
    git clone https://github.com/YOUR_USERNAME/4GZLYNZ.git
    cd 4GZLYNZ
    ```
3.  **Add Upstream Remote:**
    ```bash
    git remote add upstream https://github.com/SparkTorrent/4GZLYNZ.git
    ```
    This allows you to fetch changes from the main project.
4.  **Create a New Branch:** Always work on a new branch for your feature or bug fix.
    ```bash
    git checkout -b feature/your-awesome-feature-name
    # OR
    git checkout -b bugfix/fix-that-nasty-bug
    ```
5.  **Develop Your Changes:** Make your code changes, ensuring they adhere to our coding standards (see "Code Style" below).
6.  **Write Tests:** For any new features or bug fixes, ensure you write comprehensive tests. See "Testing Guidelines" below.
7.  **Run Tests:** Before committing, run all tests to ensure nothing has broken.
    ```bash
    bundle exec rspec
    ```
8.  **Commit Your Changes:** Write clear, concise commit messages.
    ```bash
    git commit -m "feat: Add new awesome feature"
    # OR
    git commit -m "fix: Resolve issue with user login"
    ```
9.  **Rebase (Optional but Recommended):** Keep your branch updated with the latest changes from `upstream/main` before pushing.
    ```bash
    git fetch upstream
    git rebase upstream/main
    ```
10. **Push to Your Fork:**
    ```bash
    git push origin feature/your-awesome-feature-name
    ```
11. **Create a Pull Request:** Go to your fork on GitHub and open a pull request to the `main` branch of `SparkTorrent/4GZLYNZ`. Provide a detailed description of your changes.

### Testing Guidelines

*   **RSpec:** All new Ruby code (models, controllers, services) should be accompanied by RSpec tests.
*   **Capybara:** For significant UI interactions or feature flows, write Capybara feature tests.
*   **FactoryBot:** Use FactoryBot for creating test data.
*   **Coverage:** Aim for high test coverage, but prioritize meaningful tests over simply hitting lines of code.

### Pull Request Process

*   **Clear Title:** Start your PR title with `feat:`, `fix:`, `docs:`, `refactor:`, etc.
*   **Detailed Description:** Explain *what* your PR does, *why* it's necessary, and *how* it was implemented.
*   **Link to Issues:** Reference any related issues (e.g., `Closes #123`, `Fixes #456`).
*   **Screenshots/Gifs:** For UI changes, include relevant visual aids.
*   **Code Review:** Be prepared for constructive feedback during the code review process. Address comments promptly.

### Code of Conduct

Please note that SparkTorrent - 4GZLYNZ has a [Code of Conduct](CODE_OF_CONDUCT.md). We expect all contributors to adhere to it.

---

## ✅ Testing

To ensure the stability and quality of SparkTorrent - 4GZLYNZ, we maintain a comprehensive test suite.

**Running all tests:**

```bash
# Local
bundle exec rspec

# Docker
docker-compose run web bundle exec rspec
```

**Running specific tests:**

```bash
# By file
bundle exec rspec spec/models/user_spec.rb

# By line number
bundle exec rspec spec/features/auth_spec.rb:25
```

**Viewing test coverage:**

We use SimpleCov for test coverage reporting. After running tests, open `coverage/index.html` in your browser:

```bash
open coverage/index.html
```

---

## ☁️ Deployment

Deploying SparkTorrent - 4GZLYNZ to a production environment involves several considerations for scalability, security, and performance.

**General Steps (Platform Agnostic):**

1.  **Environment Variables:** Securely configure all necessary environment variables (e.g., `SECRET_KEY_BASE`, `DATABASE_URL`, `REDIS_URL`, API keys, etc.). Avoid hardcoding sensitive information.
2.  **Database Provisioning:** Set up a production-grade PostgreSQL database instance (e.g., AWS RDS, Heroku Postgres, DigitalOcean Managed Database).
3.  **Redis Provisioning:** Set up a production-grade Redis instance for caching and Sidekiq (e.g., AWS ElastiCache, Heroku Redis, DigitalOcean Managed Redis).
4.  **Asset Precompilation:** Precompile frontend assets for production.
    ```bash
    RAILS_ENV=production bundle exec rails assets:precompile
    ```
5.  **Web Server:** Use a production-ready web server (e.g., Puma, Unicorn) behind a reverse proxy (e.g., Nginx, Caddy, Apache).
6.  **Background Jobs:** Ensure Sidekiq is running as a separate process to handle background tasks (e.g., email sending, torrent processing).
7.  **Process Manager:** Use a process manager (e.g., Systemd, Supervisord, PM2) to keep your Rails app, Sidekiq, and Webpack processes running reliably.
8.  **Monitoring & Logging:** Set up robust monitoring (e.g., Prometheus, Datadog) and centralized logging (e.g., ELK stack, Loggly) to track application health and performance.
9.  **SSL/TLS:** Always deploy with HTTPS to encrypt traffic.
10. **Firewall Rules:** Restrict network access to only necessary ports.

**Example Deployment Platforms:**

*   **Heroku:** A platform-as-a-service (PaaS) that offers easy deployment for Rails applications.
    *   `heroku create my-sparktorrent-app`
    *   `git push heroku main`
    *   `heroku run rails db:migrate`
    *   Configure add-ons for PostgreSQL, Redis, and ensure a Sidekiq worker dyno is running.
*   **AWS EC2/DigitalOcean Droplets (VPS):** For more control, deploy to a virtual private server. This typically involves:
    *   Setting up an OS (Ubuntu/Debian recommended).
    *   Installing Ruby, Rails, PostgreSQL, Redis, Nginx, Puma.
    *   Using Capistrano or a similar deployment tool for automation.
    *   Leveraging Docker and Docker Compose for a more consistent deployment (see below).
*   **Docker Swarm/Kubernetes:** For highly scalable and resilient deployments, container orchestration platforms are ideal. Our `Dockerfile` and `docker-compose.yml` provide a strong foundation for this.

**Docker for Production:**

The provided `Dockerfile` is optimized for production. For production deployment with Docker:

1.  Build your production image:
    ```bash
    docker build -t sparktorrent:latest .
    ```
2.  Run the container(s), linking to external PostgreSQL/Redis instances or using `docker-compose.prod.yml` (if created) for a multi-service setup.
    ```bash
    docker run -p 3000:3000 -e RAILS_ENV=production -e SECRET_KEY_BASE=<your_prod_key> -e DATABASE_URL=<your_prod_db_url> -e REDIS_URL=<your_prod_redis_url> sparktorrent:latest
    ```
    Ensure you also run Sidekiq in a separate container or process for background jobs.

---

## 📜 Licensing

SparkTorrent - 4GZLYNZ is open-source and released under the **MIT License**.

You are free to use, modify, and distribute this software, provided you adhere to the terms of the MIT License. See the `LICENSE` file for the full text.

---

## 🙏 Acknowledgements

We extend our sincere gratitude to:

*   The **Ruby on Rails** core team and community for building such an incredible framework.
*   The creators and maintainers of **PostgreSQL**, **Redis**, and **Sidekiq** for their robust and essential technologies.
*   The **Tailwind CSS** and **Stimulus.js** communities for empowering modern frontend development.
*   The **BitTorrent protocol** developers for laying the groundwork for decentralized file sharing.
*   All the open-source contributors whose libraries and tools we rely on.
*   Our early testers and community members for their invaluable feedback and support.

---

## 📬 Contact

Have questions, suggestions, or want to get involved? Feel free to reach out!

*   **GitHub Issues:** For bug reports and feature requests, please use our [GitHub Issues page](https://github.com/SparkTorrent/4GZLYNZ/issues).
*   **Email:** team@sparktorrent.io (conceptual)
*   **Discord/Community Forum:** (Links to be established)

Join us in building the future of decentralized content sharing!