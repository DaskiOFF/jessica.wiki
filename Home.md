Welcome to the jessica wiki!

Update brew

1. `brew create 'https://github.com/daskioff/jessica/archive/1.4.tar.gz'`
1. Copy `url` and `sha256`
1. Update `url` and `sha256` in [homebrew-jessica](https://github.com/DaskiOFF/homebrew-jessica/blob/master/jessica.rb)
1. Remove on your mac /usr/local/Homebrew/Library/Taps/homebrew/homebrew-core/Formula/jessica.rb
1. If first time call `brew tap daskioff/jessica`