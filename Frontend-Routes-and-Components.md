# Frontend Routes 

## Not Logged In?
1. `/`
   * `Splash`
   * `SessionForm`
2. `/login`
   * `SessionForm`
3. `/signup`
   * `SessionForm`

## Logged In?
1. `/home`
   * `PinIndex`
   * `PinIndexItem`
2. `/users/:userId`
   * `Profile`
     * `SavedPinsIndex`
       * `SavedPinsIndexItem`
3. `/pins/new`
   * `NewPinForm`
4. `/pins/:pinId`
   * `PinShow`
5. `/pins/:pinId/edit`
   * `EditPinForm`

