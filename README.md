# Master.dev: Getting Started with Rails

This is a companion repo for the [Getting Started with Rails](https://master.dev/courses/rails/) course from [Master.dev](https://master.dev). The code in this repo is an example of the application that's build from scratch throughout the course. 

## Setup

```bash
curl https://mise.run | sh
mise settings ruby.compile=false
mise use -g ruby@4
gem install rails
```

If you have any issues getting Ruby or Rails setup, see the [setup guide](https://guides.rubyonrails.org/install_ruby_on_rails.html#choose-your-operating-system). Note: Check the last line of your `.zshrc` to make sure the `eval` ends up on it’s own line and not appended to the end of the last line.
