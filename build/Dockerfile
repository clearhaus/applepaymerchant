FROM ruby:3.4-slim-trixie

EXPOSE 8080/tcp

COPY . /opt/applepaymerchant/
WORKDIR /opt/applepaymerchant/

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        make gcc libc6-dev libssl-dev && \
    bundle install && \
    apt-get --purge remove -y \
        make gcc libc6-dev libssl-dev && \
    apt-get --purge autoremove -y && \
    # perl-base is essential, hence --allow-remove-essential; nothing in this
    # image needs perl at runtime.
    apt-get purge -y --allow-remove-essential perl-base && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

CMD exec bundle exec puma --config config/puma.rb
