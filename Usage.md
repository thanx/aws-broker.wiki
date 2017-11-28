### Usage Details

This essentially abstracts the following:

    # app/models/user.rb
    class User < ActiveRecord::Base
      after_commit on: :create do
        Broker.publish(:user, event: :create, id: id)
      end
    end

Queues are determined automatically:

    class User            # queue :user
    class User::Facebook  # queue :user_facebook

### Shoryuken Support

The `Shoryuken::Subscriber` class...