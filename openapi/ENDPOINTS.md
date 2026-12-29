# Endpoints

Gerado por `tools/openapigen` a partir das operações registradas. Não edite à mão.

Colunas: **Sem token** (sim = chamada sem autenticação; a proteção é limite de taxa, assinatura ou prova de trabalho), **Permissão** (`x-dansp-permission`), **Escopo** (`store`, `platform`, `organization`…), **Idem.** (exige `Idempotency-Key`), **Pág.** (aceita `limit`/`page`/`cursor`).

## control-plane-api (344 operações)

| Método | Caminho | Operação | Resumo | Sem token | Permissão | Escopo | Idem. | Pág. |
|---|---|---|---|---|---|---|---|---|
| POST | `/v1/accounts/password-recovery` | `identity.accountRecovery.start` | Ask for a panel's password recovery link | sim |  |  |  |  |
| POST | `/v1/accounts/password-recovery/finish` | `identity.accountRecovery.finish` | Set a panel's new password with the recovery link | sim |  |  |  |  |
| GET | `/v1/cdls` | `cdl.cdls.list` | List CDLs |  | `cdl.cdls.read` | platform |  | sim |
| POST | `/v1/cdls` | `cdl.cdls.create` | Register a CDL |  | `cdl.cdls.manage` | platform | sim |  |
| GET | `/v1/cdls/{cdl_id}` | `cdl.cdls.get` | Get a CDL |  | `cdl.cdls.read` | platform |  |  |
| GET | `/v1/cells` | `controlplane.cells.list` | List cells |  | `controlplane.cells.read` | platform |  | sim |
| POST | `/v1/cells` | `controlplane.cells.create` | Create cell |  | `controlplane.cells.create` | platform | sim |  |
| GET | `/v1/cells/{cell_id}` | `controlplane.cells.get` | Get cell |  | `controlplane.cells.read` | platform |  |  |
| POST | `/v1/cells/{cell_id}/activate` | `controlplane.cells.activate` | Activate cell |  | `controlplane.cells.manage` | platform | sim |  |
| PUT | `/v1/cells/{cell_id}/database` | `controlplane.databases.set` | Set cell database |  | `controlplane.cells.manage` | platform | sim |  |
| POST | `/v1/cells/{cell_id}/drain` | `controlplane.cells.drain` | Drain cell |  | `controlplane.cells.manage` | platform | sim |  |
| POST | `/v1/cells/{cell_id}/retire` | `controlplane.cells.retire` | Retire cell |  | `controlplane.cells.manage` | platform | sim |  |
| GET | `/v1/cobrowse/sessions` | `identity.cobrowse.list` | Co-browsing sessions |  | `identity.cobrowse.view` | platform |  | sim |
| POST | `/v1/cobrowse/sessions` | `identity.cobrowse.request` | Ask a person to co-browse |  | `identity.cobrowse.view` | platform | sim |  |
| POST | `/v1/cobrowse/sessions/{session_id}/end` | `identity.cobrowse.end` | End a co-browsing session |  | `identity.cobrowse.view` | platform |  |  |
| POST | `/v1/cobrowse/sessions/{session_id}/frames` | `identity.cobrowse.operatorFrames` | Send to the person's page |  | `identity.cobrowse.view` | platform |  |  |
| GET | `/v1/cobrowse/sessions/{session_id}/stream` | `identity.cobrowse.stream` | Follow a co-browsing session |  | `identity.cobrowse.view` | platform |  |  |
| GET | `/v1/cobrowse/settings` | `identity.cobrowse.settings` | Co-browsing switches |  | `identity.cobrowse.manage` | platform |  |  |
| PUT | `/v1/cobrowse/settings` | `identity.cobrowse.setGlobal` | Turn co-browsing on or off |  | `identity.cobrowse.manage` | platform |  |  |
| PUT | `/v1/cobrowse/settings/stores/{store_id}` | `identity.cobrowse.setStore` | Turn co-browsing on or off for a store |  | `identity.cobrowse.manage` | platform |  |  |
| GET | `/v1/connectors` | `integrations.connectors.list` | List platform connectors |  | `integrations.connections.read` | platform |  |  |
| GET | `/v1/connectors/schemas` | `integrations.connectors.schemas` | List connector schemas |  | `integrations.connections.read` | platform |  |  |
| DELETE | `/v1/connectors/{adapter}` | `integrations.connectors.remove` | Remove a platform connector |  | `integrations.connections.manage` | platform | sim |  |
| PUT | `/v1/connectors/{adapter}` | `integrations.connectors.set` | Configure a platform connector |  | `integrations.connections.manage` | platform | sim |  |
| POST | `/v1/connectors/{adapter}/disable` | `integrations.connectors.disable` | Disable a platform connector |  | `integrations.connections.manage` | platform | sim |  |
| POST | `/v1/connectors/{adapter}/enable` | `integrations.connectors.enable` | Enable a platform connector |  | `integrations.connections.manage` | platform | sim |  |
| PUT | `/v1/connectors/{adapter}/environment` | `integrations.connectors.switchEnvironment` | Switch a platform connector environment |  | `integrations.connections.manage` | platform | sim |  |
| POST | `/v1/connectors/{adapter}/test` | `integrations.connectors.test` | Test a platform connector |  | `integrations.connections.manage` | platform | sim |  |
| POST | `/v1/connectors/{adapter}/test-draft` | `integrations.connectors.testDraft` | Test platform connector settings before saving them |  | `integrations.connections.manage` | platform | sim |  |
| GET | `/v1/consents` | `privacy.consents.list` | List an account's consents |  | `privacy.consents.read` | platform |  |  |
| POST | `/v1/couriers/signup` | `identity.couriers.signup` | Create my courier account | sim |  |  |  |  |
| GET | `/v1/customers/me` | `identity.customers.me` | Read my buyer account |  | `identity.profile.read` | platform |  |  |
| PATCH | `/v1/customers/me` | `identity.customers.update` | Change my name, phone or CPF/CNPJ |  | `identity.profile.write` | platform |  |  |
| GET | `/v1/customers/me/addresses` | `identity.customerAddresses.list` | List my addresses |  | `identity.profile.read` | platform |  |  |
| POST | `/v1/customers/me/addresses` | `identity.customerAddresses.create` | Save an address |  | `identity.profile.write` | platform |  |  |
| DELETE | `/v1/customers/me/addresses/{address_id}` | `identity.customerAddresses.delete` | Remove an address |  | `identity.profile.write` | platform |  |  |
| PUT | `/v1/customers/me/addresses/{address_id}` | `identity.customerAddresses.update` | Replace an address |  | `identity.profile.write` | platform |  |  |
| POST | `/v1/customers/password-recovery` | `identity.passwordRecovery.start` | Ask for a password recovery link | sim |  |  |  |  |
| POST | `/v1/customers/password-recovery/finish` | `identity.passwordRecovery.finish` | Set a new password with the recovery link | sim |  |  |  |  |
| POST | `/v1/customers/signup` | `identity.customers.signup` | Create my buyer account | sim |  |  |  |  |
| GET | `/v1/dev/test-data/person` | `controlplane.testdata.read` | Make fake people for tests |  | `controlplane.testdata.read` | platform |  |  |
| GET | `/v1/extensions` | `extensions.extensions.list` | List registered extensions |  | `extensions.extensions.read` | platform |  | sim |
| POST | `/v1/extensions` | `extensions.extensions.submit` | Register a version of an extension |  | `extensions.extensions.write` | platform | sim |  |
| GET | `/v1/extensions/{extension_id}` | `extensions.extensions.get` | Get a registration |  | `extensions.extensions.read` | platform |  |  |
| POST | `/v1/extensions/{extension_id}/approve` | `extensions.extensions.approve` | Lets an extension be installed. The decision names who made it. |  | `extensions.extensions.review` | platform | sim |  |
| POST | `/v1/extensions/{extension_id}/reject` | `extensions.extensions.reject` | Refuses an extension, with a reason the publisher reads. |  | `extensions.extensions.review` | platform | sim |  |
| POST | `/v1/extensions/{extension_id}/suspend` | `extensions.extensions.suspend` | Stops an approved extension everywhere at once. The registration stays: an incident is read from the record of what ran. |  | `extensions.extensions.review` | platform | sim |  |
| GET | `/v1/health/liveness` | `health.liveness.get` | Get liveness | sim |  |  |  |  |
| GET | `/v1/health/readiness` | `health.readiness.get` | Get readiness | sim |  |  |  |  |
| GET | `/v1/me` | `identity.me.get` | My account |  | `identity.profile.read` | platform |  |  |
| PATCH | `/v1/me` | `identity.me.update` | Change my name |  | `identity.profile.write` | platform |  |  |
| GET | `/v1/me/avatar` | `identity.me.avatar` | My photo |  | `identity.profile.read` | platform |  |  |
| PUT | `/v1/me/avatar` | `identity.me.setAvatar` | Change my photo |  | `identity.profile.write` | platform | sim |  |
| GET | `/v1/me/cobrowse` | `identity.me.cobrowse` | My co-browsing requests |  | `identity.profile.read` | platform |  |  |
| GET | `/v1/me/cobrowse/stream` | `identity.me.cobrowseStream` | Follow my co-browsing |  | `identity.profile.read` | platform |  |  |
| POST | `/v1/me/cobrowse/{session_id}/consent` | `identity.me.cobrowseConsent` | Accept co-browsing |  | `identity.profile.write` | platform |  |  |
| POST | `/v1/me/cobrowse/{session_id}/end` | `identity.me.cobrowseEnd` | Stop co-browsing |  | `identity.profile.write` | platform |  |  |
| POST | `/v1/me/cobrowse/{session_id}/frames` | `identity.me.cobrowseFrames` | Share my screen |  | `identity.profile.write` | platform |  |  |
| POST | `/v1/me/cobrowse/{session_id}/revoke-control` | `identity.me.cobrowseRevokeControl` | Withdraw control |  | `identity.profile.write` | platform |  |  |
| GET | `/v1/me/contacts` | `identity.myContacts.list` | My proved contacts |  | `identity.profile.read` | platform |  |  |
| POST | `/v1/me/contacts/verifications` | `identity.myContacts.verify` | Send a code to my new contact |  | `identity.profile.write` | platform | sim |  |
| POST | `/v1/me/contacts/verifications/{verification_id}/confirm` | `identity.myContacts.confirm` | Confirm my new contact |  | `identity.profile.write` | platform | sim |  |
| POST | `/v1/me/email` | `identity.me.email` | Change my e-mail |  | `identity.profile.write` | platform |  |  |
| POST | `/v1/me/email/confirm` | `identity.me.emailConfirm` | Confirm an e-mail change | sim |  |  |  |  |
| DELETE | `/v1/me/mfa` | `identity.me.mfaDisable` | Turn my second factor off |  | `identity.profile.write` | platform | sim |  |
| GET | `/v1/me/mfa` | `identity.me.mfa` | My second factor |  | `identity.profile.read` | platform |  |  |
| POST | `/v1/me/mfa/confirm` | `identity.me.mfaConfirm` | Turn the second factor on |  | `identity.profile.write` | platform | sim |  |
| POST | `/v1/me/mfa/enroll` | `identity.me.mfaEnroll` | Start setting up an authenticator app |  | `identity.profile.write` | platform | sim |  |
| POST | `/v1/me/password` | `identity.me.password` | Change my password |  | `identity.profile.write` | platform |  |  |
| GET | `/v1/me/permissions` | `identity.me.permissions` | My effective platform permissions |  | `identity.profile.read` | platform |  |  |
| GET | `/v1/me/push-devices` | `notifications.pushDevices.list` | List my phones registered for pushes |  | `notifications.devices.read` | platform |  |  |
| PUT | `/v1/me/push-devices` | `notifications.pushDevices.register` | Register this phone for pushes |  | `notifications.devices.write` | platform |  |  |
| DELETE | `/v1/me/push-devices/{device_id}` | `notifications.pushDevices.remove` | Stop pushes to a phone |  | `notifications.devices.write` | platform |  |  |
| GET | `/v1/me/sessions` | `identity.me.sessions` | List my sessions |  | `identity.profile.read` | platform |  |  |
| DELETE | `/v1/me/sessions/{session_id}` | `identity.me.endSession` | End one of my sessions |  | `identity.profile.write` | platform | sim |  |
| GET | `/v1/modules` | `controlplane.modules.list` | List modules |  | `controlplane.modules.read` | platform |  | sim |
| GET | `/v1/modules/defaults` | `controlplane.modules.defaults` | Read module defaults |  | `controlplane.policies.read` | platform |  |  |
| PUT | `/v1/modules/defaults` | `controlplane.modules.setDefaults` | Set module defaults |  | `controlplane.policies.manage` | platform | sim |  |
| POST | `/v1/modules/enable-all` | `controlplane.modules.enableAllEverywhere` | Enable every module in every store |  | `controlplane.modules.manage` | platform | sim |  |
| POST | `/v1/modules/{module_id}/kill-switch` | `controlplane.moduleKillSwitches.activate` | Activate kill switch |  | `controlplane.modules.kill` | platform | sim |  |
| POST | `/v1/modules/{module_id}/kill-switch/deactivate` | `controlplane.moduleKillSwitches.deactivate` | Lift kill switch |  | `controlplane.modules.kill` | platform | sim |  |
| GET | `/v1/organizations` | `organizations.organizations.list` | List organizations |  | `organizations.organizations.read` | platform |  | sim |
| POST | `/v1/organizations` | `organizations.organizations.create` | Create organization |  | `organizations.organizations.create` | platform | sim |  |
| GET | `/v1/organizations/{organization_id}` | `organizations.organizations.get` | Get organization |  | `organizations.organizations.read` | organization |  |  |
| PATCH | `/v1/organizations/{organization_id}` | `organizations.organizations.rename` | Rename organization |  | `organizations.organizations.create` | organization | sim |  |
| GET | `/v1/organizations/{organization_id}/accounts` | `organizations.accounts.list` | List accounts |  | `organizations.accounts.read` | organization |  |  |
| POST | `/v1/organizations/{organization_id}/accounts` | `organizations.accounts.create` | Create account |  | `organizations.accounts.create` | organization | sim |  |
| GET | `/v1/organizations/{organization_id}/approval-requests` | `controlplane.approvals.list` | List what is waiting on a decision |  | `controlplane.approvals.read` | organization |  | sim |
| POST | `/v1/organizations/{organization_id}/approval-requests` | `controlplane.approvals.request` | Ask for an approval |  | `controlplane.approvals.decide` | organization | sim |  |
| DELETE | `/v1/organizations/{organization_id}/approval-requests/{request_id}` | `controlplane.approvals.cancel` | Withdraw a request |  | `controlplane.approvals.decide` | organization | sim |  |
| POST | `/v1/organizations/{organization_id}/approval-requests/{request_id}/approve` | `controlplane.approvals.approve` | Approve a request |  | `controlplane.approvals.decide` | organization | sim |  |
| GET | `/v1/organizations/{organization_id}/audit-events` | `audit.events.list` | List audit events |  | `audit.events.read` | organization |  | sim |
| GET | `/v1/organizations/{organization_id}/cdl` | `cdl.cdls.mine` | Get the CDL of an organization |  | `cdl.stores.read` | organization |  |  |
| PATCH | `/v1/organizations/{organization_id}/cdl` | `cdl.cdls.update` | Change the CDL of an organization |  | `cdl.cdls.write` | organization | sim |  |
| POST | `/v1/organizations/{organization_id}/cdl/store-imports` | `cdl.stores.import` | Import stores |  | `cdl.stores.import` | organization | sim |  |
| GET | `/v1/organizations/{organization_id}/cdl/stores` | `cdl.stores.list` | List imported stores |  | `cdl.stores.read` | organization |  | sim |
| POST | `/v1/organizations/{organization_id}/members` | `identity.organizationMembers.invite` | Invite a member with a new login |  | `identity.memberships.write` | organization | sim |  |
| GET | `/v1/organizations/{organization_id}/memberships` | `identity.organizationMemberships.list` | List organization memberships |  | `identity.memberships.read` | organization |  | sim |
| POST | `/v1/organizations/{organization_id}/memberships` | `identity.organizationMemberships.create` | Grant organization membership |  | `identity.memberships.write` | organization | sim |  |
| DELETE | `/v1/organizations/{organization_id}/memberships/{membership_id}` | `identity.organizationMemberships.delete` | Revoke organization membership |  | `identity.memberships.write` | organization |  |  |
| PATCH | `/v1/organizations/{organization_id}/memberships/{membership_id}` | `identity.organizationMemberships.update` | Change the roles and direct permissions of an organization membership |  | `identity.memberships.write` | organization |  |  |
| DELETE | `/v1/organizations/{organization_id}/relocations/{relocation_id}` | `controlplane.relocations.cancel` | Withdraw a relocation |  | `controlplane.relocations.manage` | organization | sim |  |
| GET | `/v1/organizations/{organization_id}/revoked-credentials` | `identity.credentials.listRevoked` | List revocations of a subject |  | `identity.credentials.read` | organization |  | sim |
| POST | `/v1/organizations/{organization_id}/revoked-credentials` | `identity.credentials.revoke` | Revoke a credential |  | `identity.credentials.write` | organization | sim |  |
| POST | `/v1/organizations/{organization_id}/revoked-credentials/bulk` | `identity.credentials.revokeMany` | Revoke many credentials at once |  | `identity.credentials.write` | organization | sim |  |
| GET | `/v1/organizations/{organization_id}/roles` | `identity.organizationRoles.list` | List organization roles |  | `identity.roles.read` | organization |  | sim |
| POST | `/v1/organizations/{organization_id}/roles` | `identity.organizationRoles.create` | Create an organization role |  | `identity.roles.write` | organization | sim |  |
| DELETE | `/v1/organizations/{organization_id}/roles/{role_name}` | `identity.organizationRoles.delete` | Delete an organization role |  | `identity.roles.write` | organization |  |  |
| PUT | `/v1/organizations/{organization_id}/roles/{role_name}` | `identity.organizationRoles.update` | Edit an organization role |  | `identity.roles.write` | organization | sim |  |
| POST | `/v1/organizations/{organization_id}/store-imports` | `stores.stores.import` | Import stores |  | `stores.stores.create` | organization | sim |  |
| GET | `/v1/organizations/{organization_id}/stores` | `stores.stores.list` | List stores |  | `stores.stores.list` | organization |  | sim |
| POST | `/v1/organizations/{organization_id}/stores` | `stores.stores.create` | Create store |  | `stores.stores.create` | organization | sim |  |
| POST | `/v1/organizations/{organization_id}/stores/{store_id}/block` | `stores.stores.block` | Block store |  | `stores.stores.block` | organization | sim |  |
| GET | `/v1/organizations/{organization_id}/stores/{store_id}/relocations` | `controlplane.relocations.list` | A store's moves and transfers |  | `controlplane.relocations.read` | organization |  |  |
| POST | `/v1/organizations/{organization_id}/stores/{store_id}/relocations` | `controlplane.relocations.manage` | Ask to move a store to another cell or to transfer it |  | `controlplane.relocations.manage` | organization | sim |  |
| GET | `/v1/organizations/{organization_id}/stores/{store_id}/transfer-blockers` | `controlplane.relocations.transferBlockers` | What keeps a store from changing hands |  | `controlplane.relocations.read` | organization |  |  |
| POST | `/v1/organizations/{organization_id}/stores/{store_id}/unblock` | `stores.stores.unblock` | Unblock store |  | `stores.stores.block` | organization | sim |  |
| PUT | `/v1/plans/{plan_id}/policies/{policy_key}` | `controlplane.plans.setPolicy` | Set a value for a plan |  | `controlplane.policies.manage` | platform | sim |  |
| GET | `/v1/platform/audit-events` | `audit.platformEvents.ofSubject` | A person's audit history |  | `audit.events.read` | platform |  | sim |
| GET | `/v1/platform/bootstrap` | `identity.bootstrap.status` | Is the first configuration open | sim |  |  |  |  |
| POST | `/v1/platform/bootstrap` | `identity.bootstrap.create` | Create the first develop | sim |  |  |  |  |
| PUT | `/v1/platform/brand` | `brand.platformBrand.update` | Set the platform brand |  | `brand.brand.write` | platform | sim |  |
| POST | `/v1/platform/customer-blocks` | `identity.platformCustomers.blockMany` | Block buyers in batch |  | `identity.customers.suspend` | platform | sim |  |
| GET | `/v1/platform/customer-exports` | `identity.platformCustomerList.export` | Export the buyers |  | `identity.customers.read` | platform |  |  |
| POST | `/v1/platform/customer-imports` | `identity.platformCustomers.import` | Import buyers' names |  | `identity.customers.write` | platform | sim |  |
| POST | `/v1/platform/customer-unblocks` | `identity.platformCustomers.unblockMany` | Lift buyers' blocks in batch |  | `identity.customers.suspend` | platform | sim |  |
| GET | `/v1/platform/customers` | `identity.platformCustomers.list` | List the buyers |  | `identity.customers.read` | platform |  | sim |
| GET | `/v1/platform/customers/{subject}` | `identity.platformCustomers.get` | Read a buyer |  | `identity.customers.read` | platform |  |  |
| GET | `/v1/platform/customers/{subject}/avatar-moderations` | `identity.platformCustomers.avatarHistory` | A buyer's photo history |  | `identity.customers.read` | platform |  |  |
| POST | `/v1/platform/customers/{subject}/avatar-moderations` | `identity.platformCustomers.moderateAvatar` | Replace or remove a buyer's photo |  | `identity.customers.avatars_moderate` | platform | sim |  |
| DELETE | `/v1/platform/customers/{subject}/block` | `identity.platformCustomers.unblock` | Lift a buyer's block |  | `identity.customers.suspend` | platform | sim |  |
| POST | `/v1/platform/customers/{subject}/block` | `identity.platformCustomers.block` | Block a buyer |  | `identity.customers.suspend` | platform | sim |  |
| GET | `/v1/platform/customers/{subject}/export` | `identity.platformCustomers.export` | Export a buyer |  | `identity.customers.export` | platform |  |  |
| GET | `/v1/platform/customers/{subject}/notes` | `identity.platformCustomers.notes` | A buyer's internal notes |  | `identity.customers.read` | platform |  |  |
| POST | `/v1/platform/customers/{subject}/notes` | `identity.platformCustomers.addNote` | Note something about a buyer |  | `identity.customers.notes_write` | platform | sim |  |
| POST | `/v1/platform/customers/{subject}/password` | `identity.platformCustomers.resetPassword` | Set a buyer's password |  | `identity.customers.password_reset` | platform | sim |  |
| PATCH | `/v1/platform/customers/{subject}/profile` | `identity.platformCustomers.updateProfile` | Change a buyer's name or e-mail |  | `identity.customers.write` | platform | sim |  |
| GET | `/v1/platform/customers/{subject}/sessions` | `identity.platformCustomers.sessions` | List a buyer's sessions |  | `identity.customers.read` | platform |  |  |
| DELETE | `/v1/platform/customers/{subject}/sessions/{session_id}` | `identity.platformCustomers.endSession` | End a buyer's session |  | `identity.customers.sessions_revoke` | platform | sim |  |
| DELETE | `/v1/platform/customers/{subject}/stores/{store}/block` | `identity.platformCustomers.unblockInStore` | Lift a buyer's suspension in one store |  | `identity.customers.store_block` | platform | sim |  |
| POST | `/v1/platform/customers/{subject}/stores/{store}/block` | `identity.platformCustomers.blockInStore` | Suspend a buyer in one store |  | `identity.customers.store_block` | platform | sim |  |
| GET | `/v1/platform/job-kinds` | `jobs.platformJobKinds.list` | List the kinds of job |  | `jobs.jobs.read` | platform |  |  |
| GET | `/v1/platform/jobs` | `jobs.platformJobs.list` | List the jobs of every store |  | `jobs.jobs.read` | platform |  | sim |
| GET | `/v1/platform/memberships` | `identity.platformMemberships.list` | List platform memberships |  | `identity.memberships.read` | platform |  | sim |
| POST | `/v1/platform/memberships` | `identity.platformMemberships.create` | Grant platform membership |  | `identity.memberships.write` | platform | sim |  |
| DELETE | `/v1/platform/memberships/{membership_id}` | `identity.platformMemberships.revoke` | Revoke platform membership |  | `identity.memberships.write` | platform | sim |  |
| DELETE | `/v1/platform/memberships/{membership_id}/purge` | `identity.platformMemberships.purge` | Destroy a membership for good |  | `identity.memberships.purge` | platform | sim |  |
| POST | `/v1/platform/memberships/{membership_id}/restore` | `identity.platformMemberships.restore` | Restore a revoked membership |  | `identity.memberships.write` | platform | sim |  |
| GET | `/v1/platform/mfa-requirements` | `identity.mfaRequirements.list` | Who must use a second factor |  | `identity.memberships.read` | platform |  |  |
| PUT | `/v1/platform/mfa-requirements` | `identity.mfaRequirements.set` | Require a second factor |  | `identity.mfa.enforce` | platform | sim |  |
| GET | `/v1/platform/notification-templates` | `notifications.platformTemplates.list` | List the notification templates of every store |  | `notifications.templates.read` | platform |  | sim |
| GET | `/v1/platform/notifications` | `notifications.platformDeliveries.list` | List the notifications of every store |  | `notifications.deliveries.read` | platform |  | sim |
| GET | `/v1/platform/onboarding-policies/{organization_id}` | `stores.onboardingPolicies.get` | Get onboarding policy |  | `stores.onboarding.read` | platform |  |  |
| PUT | `/v1/platform/onboarding-policies/{organization_id}` | `stores.onboardingPolicies.set` | Set onboarding policy |  | `stores.onboarding.write` | platform | sim |  |
| GET | `/v1/platform/organizations-summary` | `organizations.summary.get` | Count the organizations |  | `organizations.organizations.read` | platform |  |  |
| GET | `/v1/platform/permissions` | `identity.permissions.list` | The permission catalogue |  | `identity.roles.read` | platform |  |  |
| GET | `/v1/platform/policies` | `controlplane.platformPolicies.list` | List the platform-wide settings |  | `controlplane.policies.read` | platform |  |  |
| DELETE | `/v1/platform/policies/{policy_key}` | `controlplane.platformPolicies.clear` | Return a setting to the module default |  | `controlplane.policies.manage` | platform | sim |  |
| GET | `/v1/platform/policies/{policy_key}` | `controlplane.platformPolicies.get` | Get one platform-wide setting |  | `controlplane.policies.read` | platform |  |  |
| PUT | `/v1/platform/policies/{policy_key}` | `controlplane.platformPolicies.set` | Set a value for the whole platform |  | `controlplane.policies.manage` | platform | sim |  |
| GET | `/v1/platform/roles` | `identity.platformRoles.list` | List platform roles |  | `identity.roles.read` | platform |  | sim |
| GET | `/v1/platform/shield/bans` | `controlplane.shield.bans` | List the banned addresses |  | `controlplane.shield.read` | platform |  |  |
| POST | `/v1/platform/shield/bans` | `controlplane.shield.ban` | Ban an address |  | `controlplane.shield.manage` | platform | sim |  |
| DELETE | `/v1/platform/shield/bans/{ip}` | `controlplane.shield.unban` | Lift a ban |  | `controlplane.shield.manage` | platform | sim |  |
| GET | `/v1/platform/shield/config` | `controlplane.shield.config` | Read the shield's settings |  | `controlplane.shield.read` | platform |  |  |
| PUT | `/v1/platform/shield/config` | `controlplane.shield.configure` | Change the shield's settings |  | `controlplane.shield.manage` | platform | sim |  |
| GET | `/v1/platform/shield/events` | `controlplane.shield.events` | Read the shield's live traffic |  | `controlplane.shield.read` | platform |  | sim |
| GET | `/v1/platform/shield/totals` | `controlplane.shield.totals` | Count what the shield did |  | `controlplane.shield.read` | platform |  |  |
| GET | `/v1/platform/signup-settings` | `identity.signupSettings.get` | The signup rules |  | `identity.memberships.read` | platform |  |  |
| PUT | `/v1/platform/signup-settings` | `identity.signupSettings.set` | Change the signup rules |  | `identity.credentials.write` | platform | sim |  |
| POST | `/v1/platform/store-application-decisions` | `stores.storeApplications.decideMany` | Decide store applications in batch |  | `stores.applications.review` | platform | sim |  |
| GET | `/v1/platform/store-applications` | `stores.storeApplications.list` | List store applications |  | `stores.applications.list` | platform |  | sim |
| GET | `/v1/platform/store-applications/{store_id}` | `stores.storeApplications.get` | Get store application |  | `stores.applications.read` | platform |  |  |
| POST | `/v1/platform/store-applications/{store_id}/decision` | `stores.storeApplications.decide` | Decide store application |  | `stores.applications.review` | platform | sim |  |
| POST | `/v1/platform/store-reactivations` | `stores.stores.reactivateMany` | Reactivate stores in batch |  | `stores.stores.suspend` | platform | sim |  |
| POST | `/v1/platform/store-suspensions` | `stores.stores.suspendMany` | Suspend stores in batch |  | `stores.stores.suspend` | platform | sim |  |
| GET | `/v1/platform/store-verifications` | `stores.storeVerifications.list` | List requests for the verified seal |  | `stores.verifications.review` | platform |  | sim |
| GET | `/v1/platform/store-verifications/{store_id}` | `stores.storeVerifications.get` | Get a store's verified seal |  | `stores.verifications.review` | platform |  |  |
| POST | `/v1/platform/store-verifications/{store_id}/decision` | `stores.storeVerifications.decide` | Decide the verified seal |  | `stores.verifications.review` | platform | sim |  |
| GET | `/v1/platform/storefront-appearance/{scope}/versions` | `brand.storefrontAppearances.list` | Versions of a storefront look |  | `brand.appearance.read` | platform |  |  |
| POST | `/v1/platform/storefront-appearance/{scope}/versions` | `brand.storefrontAppearances.create` | Save or schedule a storefront look |  | `brand.appearance.write` | platform | sim |  |
| DELETE | `/v1/platform/storefront-appearance/{scope}/versions/{id}` | `brand.storefrontAppearances.cancel` | Cancel a scheduled storefront look |  | `brand.appearance.write` | platform | sim |  |
| PUT | `/v1/platform/storefront-appearance/{scope}/versions/{id}` | `brand.storefrontAppearances.update` | Edit a scheduled storefront look |  | `brand.appearance.write` | platform | sim |  |
| GET | `/v1/platform/stores-summary` | `stores.summary.get` | Count the stores of the platform |  | `stores.stores.list` | platform |  |  |
| GET | `/v1/platform/stores/{store_id}/warnings` | `stores.storeWarnings.list` | List a store's warnings |  | `stores.warnings.write` | platform |  | sim |
| POST | `/v1/platform/stores/{store_id}/warnings` | `stores.storeWarnings.create` | Warn a store |  | `stores.warnings.write` | platform | sim |  |
| POST | `/v1/platform/stores/{store_id}/warnings/{warning_id}/close` | `stores.storeWarnings.close` | Close a store's warning |  | `stores.warnings.write` | platform | sim |  |
| GET | `/v1/platform/users` | `identity.platformUsers.list` | List the people with access |  | `identity.memberships.read` | platform |  | sim |
| GET | `/v1/platform/users/{subject}` | `identity.platformUsers.get` | Read a person |  | `identity.users.read` | platform |  |  |
| GET | `/v1/platform/users/{subject}/avatar-moderations` | `identity.platformUsers.avatarHistory` | Someone's photo history |  | `identity.avatars.read` | platform |  |  |
| POST | `/v1/platform/users/{subject}/avatar-moderations` | `identity.platformUsers.moderateAvatar` | Replace or remove someone's photo |  | `identity.avatars.moderate` | platform | sim |  |
| DELETE | `/v1/platform/users/{subject}/block` | `identity.platformUsers.unblock` | Lift a block |  | `identity.users.suspend` | platform | sim |  |
| POST | `/v1/platform/users/{subject}/block` | `identity.platformUsers.block` | Block a person |  | `identity.users.suspend` | platform | sim |  |
| DELETE | `/v1/platform/users/{subject}/mfa` | `identity.platformUsers.mfaReset` | Reset someone's second factor |  | `identity.mfa.reset` | platform | sim |  |
| GET | `/v1/platform/users/{subject}/mfa` | `identity.platformUsers.mfa` | Someone's second factor |  | `identity.memberships.read` | platform |  |  |
| POST | `/v1/platform/users/{subject}/password` | `identity.platformUsers.setPassword` | Set someone's password |  | `identity.credentials.write` | platform | sim |  |
| GET | `/v1/platform/users/{subject}/permissions` | `identity.platformUsers.permissions` | Someone's effective platform permissions |  | `identity.memberships.read` | platform |  |  |
| DELETE | `/v1/platform/users/{subject}/permissions/{permission}` | `identity.platformUsers.removePermission` | Remove a permission override |  | `identity.memberships.write` | platform | sim |  |
| PUT | `/v1/platform/users/{subject}/permissions/{permission}` | `identity.platformUsers.setPermission` | Grant or deny one permission to one person |  | `identity.memberships.write` | platform | sim |  |
| PATCH | `/v1/platform/users/{subject}/profile` | `identity.platformUsers.updateProfile` | Change someone's name or e-mail |  | `identity.users.write` | platform | sim |  |
| GET | `/v1/platform/users/{subject}/sessions` | `identity.platformUsers.sessions` | List someone's sessions |  | `identity.memberships.read` | platform |  |  |
| DELETE | `/v1/platform/users/{subject}/sessions/{session_id}` | `identity.platformUsers.endSession` | End someone's session |  | `identity.sessions.revoke` | platform | sim |  |
| GET | `/v1/platform/webhooks/deliveries` | `webhooks.platformDeliveries.list` | List the webhook deliveries of every store |  | `webhooks.deliveries.read` | platform |  | sim |
| GET | `/v1/platform/webhooks/subscriptions` | `webhooks.platformSubscriptions.list` | List the webhook subscriptions of every store |  | `webhooks.subscriptions.read` | platform |  | sim |
| GET | `/v1/platform/whatsapp-conversations` | `notifications.platformWhatsappConversations.list` | List the WhatsApp conversations, newest first |  | `notifications.templates.read` | platform |  | sim |
| GET | `/v1/platform/whatsapp-conversations/{conversation_id}/messages` | `notifications.platformWhatsappMessages.list` | List every message of a WhatsApp conversation |  | `notifications.templates.read` | platform |  |  |
| GET | `/v1/platform/whatsapp-lines` | `notifications.platformWhatsappLines.list` | List the WhatsApp lines that sell in conversations |  | `notifications.templates.read` | platform |  |  |
| POST | `/v1/platform/whatsapp-lines` | `notifications.platformWhatsappLines.create` | Add a WhatsApp line that sells in conversations |  | `notifications.templates.write` | platform | sim |  |
| DELETE | `/v1/platform/whatsapp-lines/{line_id}` | `notifications.platformWhatsappLines.delete` | Remove a WhatsApp line with its conversations |  | `notifications.templates.write` | platform |  |  |
| GET | `/v1/platform/whatsapp-settings` | `identity.whatsappSettings.get` | The platform's WhatsApp for codes |  | `identity.credentials.read` | platform |  |  |
| PUT | `/v1/platform/whatsapp-settings` | `identity.whatsappSettings.set` | Change the platform's WhatsApp for codes |  | `identity.credentials.write` | platform | sim |  |
| GET | `/v1/privacy-requests` | `privacy.requests.list` | List an account's requests |  | `privacy.requests.read` | platform |  | sim |
| POST | `/v1/privacy-requests` | `privacy.requests.open` | Open a data subject request |  | `privacy.requests.manage` | platform | sim |  |
| GET | `/v1/privacy-requests/late` | `privacy.requests.late` | List requests that are late or about to be |  | `privacy.requests.read` | platform |  | sim |
| POST | `/v1/privacy-requests/{request_id}/fulfil` | `privacy.requests.fulfil` | Close a request as answered |  | `privacy.requests.manage` | platform | sim |  |
| POST | `/v1/privacy-requests/{request_id}/refuse` | `privacy.requests.refuse` | Close a request as refused |  | `privacy.requests.manage` | platform | sim |  |
| POST | `/v1/privacy-requests/{request_id}/verify-identity` | `privacy.requests.verifyIdentity` | Verify the identity behind a request |  | `privacy.requests.manage` | platform | sim |  |
| POST | `/v1/privacy-subjects/erase` | `privacy.subjects.erase` | Erase everything held about a subject |  | `privacy.requests.manage` | platform | sim |  |
| GET | `/v1/privacy-subjects/export` | `privacy.subjects.export` | Export everything held about a subject |  | `privacy.requests.manage` | platform |  |  |
| GET | `/v1/privacy-subjects/legal-holds` | `privacy.legalHolds.list` | List a subject's legal holds |  | `privacy.requests.read` | platform |  |  |
| POST | `/v1/privacy-subjects/legal-holds` | `privacy.legalHolds.apply` | Apply a legal hold |  | `privacy.requests.manage` | platform | sim |  |
| POST | `/v1/privacy-subjects/legal-holds/lift` | `privacy.legalHolds.lift` | Lift a legal hold |  | `privacy.requests.manage` | platform | sim |  |
| GET | `/v1/privacy-subjects/modules` | `privacy.subjects.modules` | List the modules a request reaches |  | `privacy.requests.read` | platform |  |  |
| GET | `/v1/public/brand` | `brand.publicBrand.get` | The platform brand | sim |  |  |  |  |
| GET | `/v1/public/storefront-appearance` | `brand.publicStorefrontAppearance.get` | The look a storefront shows now | sim |  |  |  |  |
| GET | `/v1/public/tools` | `integrations.publicTools.list` | Public tools of the platform | sim |  |  |  |  |
| POST | `/v1/sellers/signup` | `identity.sellers.signup` | Open my store | sim |  |  |  |  |
| POST | `/v1/shield/challenge` | `controlplane.shield.challenge` | Get a proof-of-work challenge for a form | sim |  |  |  |  |
| GET | `/v1/signup/options` | `identity.signup.options` | What a signup asks for | sim |  |  |  |  |
| POST | `/v1/storefronts/{store_id}/contact-messages` | `storefront.contactMessages.create` | Write to the store | sim |  |  |  |  |
| POST | `/v1/storefronts/{store_id}/customers/signup` | `identity.customers.signupAtStore` | Create my buyer account at a shop | sim |  |  |  |  |
| POST | `/v1/storefronts/{store_id}/newsletter` | `storefront.newsletter.subscribe` | Subscribe to the store's newsletter | sim |  |  |  |  |
| POST | `/v1/storefronts/{store_id}/newsletter/confirm` | `storefront.newsletter.confirm` | Confirm a newsletter subscription | sim |  |  |  |  |
| POST | `/v1/storefronts/{store_id}/newsletter/unsubscribe` | `storefront.newsletter.unsubscribe` | Leave the store's newsletter | sim |  |  |  |  |
| GET | `/v1/storefronts/{store_id}/web-push` | `notifications.webPush.get` | Whether the storefront offers browser notifications | sim |  |  |  |  |
| GET | `/v1/stores` | `stores.platform.list` | List the stores of the platform |  | `stores.stores.list` | platform |  | sim |
| GET | `/v1/stores/{store_id}` | `stores.stores.get` | Get store |  | `stores.stores.read` | store |  |  |
| PATCH | `/v1/stores/{store_id}` | `stores.stores.update` | Update store |  | `stores.stores.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/application` | `stores.storeApplications.mine` | Get the store's application |  | `stores.stores.read` | store |  |  |
| PATCH | `/v1/stores/{store_id}/application` | `stores.storeApplications.save` | Save the store's application |  | `stores.stores.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/application/submit` | `stores.storeApplications.submit` | Send the store's application |  | `stores.stores.manage` | store | sim |  |
| PUT | `/v1/stores/{store_id}/branding` | `stores.branding.set` | Set the shop's logo and cover |  | `stores.stores.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/connectors` | `integrations.storeConnectors.list` | List store connectors |  | `integrations.connections.read` | store |  |  |
| DELETE | `/v1/stores/{store_id}/connectors/{adapter}` | `integrations.storeConnectors.remove` | Remove a store connector |  | `integrations.connections.manage` | store | sim |  |
| PUT | `/v1/stores/{store_id}/connectors/{adapter}` | `integrations.storeConnectors.set` | Configure a store connector |  | `integrations.connections.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/connectors/{adapter}/disable` | `integrations.storeConnectors.disable` | Disable a store connector |  | `integrations.connections.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/connectors/{adapter}/enable` | `integrations.storeConnectors.enable` | Enable a store connector |  | `integrations.connections.manage` | store | sim |  |
| PUT | `/v1/stores/{store_id}/connectors/{adapter}/environment` | `integrations.storeConnectors.switchEnvironment` | Switch a store connector environment |  | `integrations.connections.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/connectors/{adapter}/test` | `integrations.storeConnectors.test` | Test a store connector |  | `integrations.connections.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/connectors/{adapter}/test-draft` | `integrations.storeConnectors.testDraft` | Test store connector settings before saving them |  | `integrations.connections.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/consents` | `privacy.consents.grant` | Record a consent |  | `privacy.consents.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/consents/withdraw` | `privacy.consents.withdraw` | Withdraw a consent |  | `privacy.consents.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/contact-messages` | `stores.contactMessages.list` | List the messages visitors wrote to the store |  | `stores.messages.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/contact-messages/{message_id}` | `stores.contactMessages.get` | Read one message a visitor wrote to the store |  | `stores.messages.read` | store |  |  |
| GET | `/v1/stores/{store_id}/customer-exports` | `identity.storeCustomers.export` | Export the store's customers |  | `stores.customers.read` | store |  |  |
| GET | `/v1/stores/{store_id}/customers` | `identity.storeCustomers.list` | List the store's customers |  | `stores.customers.read` | store |  | sim |
| DELETE | `/v1/stores/{store_id}/customers/{subject}/block` | `identity.storeCustomers.unblock` | Lift the store's suspension of a customer |  | `stores.customers.block` | store |  |  |
| POST | `/v1/stores/{store_id}/customers/{subject}/block` | `identity.storeCustomers.block` | Suspend a customer in this store |  | `stores.customers.block` | store |  |  |
| GET | `/v1/stores/{store_id}/erp/adapters` | `integrations.erpAdapters.list` | List ERP connectors |  | `integrations.erp_sync.read` | store |  |  |
| GET | `/v1/stores/{store_id}/erp/runs/{run_id}` | `integrations.erpRuns.get` | Get an ERP sync run |  | `integrations.erp_sync.read` | store |  |  |
| POST | `/v1/stores/{store_id}/erp/{connection_id}/items` | `integrations.erpItems.push` | Push products from the ERP |  | `integrations.erp_sync.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/erp/{connection_id}/mappings` | `integrations.erpMappings.list` | List ERP product links |  | `integrations.erp_sync.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/erp/{connection_id}/pull` | `integrations.erpSync.pull` | Pull products from the ERP now |  | `integrations.erp_sync.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/erp/{connection_id}/runs` | `integrations.erpRuns.list` | List ERP sync runs |  | `integrations.erp_sync.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/erp/{connection_id}/settings` | `integrations.erpSettings.get` | Get ERP sync settings |  | `integrations.erp_sync.read` | store |  |  |
| PUT | `/v1/stores/{store_id}/erp/{connection_id}/settings` | `integrations.erpSettings.put` | Set ERP sync settings |  | `integrations.erp_sync.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/hostnames` | `stores.hostnames.list` | List hostnames |  | `stores.stores.manage` | store |  |  |
| POST | `/v1/stores/{store_id}/hostnames` | `stores.hostnames.add` | Add a custom domain |  | `stores.stores.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/hostnames/slug` | `stores.hostnames.claim` | Claim a platform subdomain |  | `stores.stores.manage` | store | sim |  |
| DELETE | `/v1/stores/{store_id}/hostnames/{hostname_id}` | `stores.hostnames.remove` | Remove a hostname |  | `stores.stores.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/hostnames/{hostname_id}/verify` | `stores.hostnames.verify` | Verify a custom domain |  | `stores.stores.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/impersonation` | `identity.impersonation.list` | Who entered this store |  | `identity.memberships.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/impersonation` | `identity.impersonation.start` | Assume a store's context |  | `identity.impersonation.use` | store | sim |  |
| DELETE | `/v1/stores/{store_id}/impersonation/{session_id}` | `identity.impersonation.end` | End an assumed context |  | `identity.impersonation.use` | store |  |  |
| GET | `/v1/stores/{store_id}/integrations` | `integrations.connections.list` | List integrations |  | `integrations.connections.read` | store |  |  |
| POST | `/v1/stores/{store_id}/integrations` | `integrations.connections.connect` | Connect an integration |  | `integrations.connections.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/integrations/{connection_id}` | `integrations.connections.get` | Get integration |  | `integrations.connections.read` | store |  |  |
| POST | `/v1/stores/{store_id}/integrations/{connection_id}/disconnect` | `integrations.connections.disconnect` | Disconnect an integration |  | `integrations.connections.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/integrations/{connection_id}/pause` | `integrations.connections.pause` | Pause an integration |  | `integrations.connections.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/integrations/{connection_id}/resume` | `integrations.connections.resume` | Resume an integration |  | `integrations.connections.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/jobs` | `jobs.jobs.list` | List jobs |  | `jobs.jobs.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/jobs/{job_id}` | `jobs.jobs.get` | Get a job |  | `jobs.jobs.read` | store |  |  |
| POST | `/v1/stores/{store_id}/jobs/{job_id}/cancel` | `jobs.jobs.cancel` | Cancel a job |  | `jobs.jobs.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/membership-exports` | `identity.storeMemberships.export` | Export store memberships |  | `identity.memberships.read` | store |  |  |
| GET | `/v1/stores/{store_id}/memberships` | `identity.storeMemberships.list` | List store memberships |  | `identity.memberships.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/memberships` | `identity.storeMemberships.create` | Grant store membership |  | `identity.memberships.write` | store | sim |  |
| DELETE | `/v1/stores/{store_id}/memberships/{membership_id}` | `identity.storeMemberships.delete` | Revoke store membership |  | `identity.memberships.write` | store |  |  |
| GET | `/v1/stores/{store_id}/modules` | `controlplane.storeModules.list` | List store modules |  | `controlplane.modules.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/modules/enable-all` | `controlplane.storeModules.enableAll` | Enable every module |  | `controlplane.modules.manage` | store | sim | sim |
| POST | `/v1/stores/{store_id}/modules/{module_id}/disable` | `controlplane.storeModules.disable` | Disable module |  | `controlplane.modules.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/modules/{module_id}/enable` | `controlplane.storeModules.enable` | Enable module |  | `controlplane.modules.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/modules/{module_id}/install` | `controlplane.storeModules.install` | Install module |  | `controlplane.modules.manage` | store | sim |  |
| DELETE | `/v1/stores/{store_id}/modules/{module_id}/purge-requests` | `controlplane.modulePurges.cancel` | Cancel a data purge request |  | `controlplane.modules.purge` | store | sim |  |
| POST | `/v1/stores/{store_id}/modules/{module_id}/purge-requests` | `controlplane.modulePurges.request` | Request a data purge |  | `controlplane.modules.purge` | store | sim |  |
| POST | `/v1/stores/{store_id}/modules/{module_id}/purge-requests/confirm` | `controlplane.modulePurges.confirm` | Confirm a data purge |  | `controlplane.modules.purge` | store | sim |  |
| POST | `/v1/stores/{store_id}/modules/{module_id}/uninstall` | `controlplane.storeModules.uninstall` | Uninstall module |  | `controlplane.modules.manage` | store | sim |  |
| PUT | `/v1/stores/{store_id}/notification-preferences` | `notifications.preferences.set` | Record a recipient's opt-out |  | `notifications.preferences.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/notification-templates` | `notifications.templates.list` | List template versions |  | `notifications.templates.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/notification-templates` | `notifications.templates.create` | Create a template version |  | `notifications.templates.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/notification-templates/{template_id}` | `notifications.templates.get` | Get a template version |  | `notifications.templates.read` | store |  |  |
| GET | `/v1/stores/{store_id}/notifications` | `notifications.deliveries.list` | List deliveries |  | `notifications.deliveries.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/notifications` | `notifications.deliveries.create` | Request a delivery |  | `notifications.deliveries.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/notifications/{delivery_id}` | `notifications.deliveries.get` | Get a delivery with its attempts |  | `notifications.deliveries.read` | store |  |  |
| POST | `/v1/stores/{store_id}/pause` | `stores.stores.pause` | Pause store |  | `stores.stores.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/pickup-address` | `stores.pickupAddress.get` | Read where couriers collect the store's orders |  | `stores.stores.read` | store |  |  |
| PUT | `/v1/stores/{store_id}/pickup-address` | `stores.pickupAddress.set` | Set where couriers collect the store's orders |  | `stores.stores.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/placement` | `controlplane.placements.get` | Get store placement |  | `controlplane.placements.read` | store |  |  |
| PUT | `/v1/stores/{store_id}/plan` | `controlplane.plans.assign` | Put a store on a plan |  | `controlplane.policies.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/policies` | `controlplane.policies.list` | List effective settings |  | `controlplane.policies.read` | store |  |  |
| DELETE | `/v1/stores/{store_id}/policies/{policy_key}` | `controlplane.policies.clear` | Remove this store's override |  | `controlplane.policies.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/policies/{policy_key}` | `controlplane.policies.get` | Get one effective setting |  | `controlplane.policies.read` | store |  |  |
| PUT | `/v1/stores/{store_id}/policies/{policy_key}` | `controlplane.policies.set` | Override a setting for this store |  | `controlplane.policies.manage` | store | sim |  |
| DELETE | `/v1/stores/{store_id}/policy-grants/{policy_key}` | `controlplane.policies.revoke` | Take back a granted key |  | `controlplane.policies.grant` | store | sim |  |
| PUT | `/v1/stores/{store_id}/policy-grants/{policy_key}` | `controlplane.policies.grant` | Let this store set a granted key |  | `controlplane.policies.grant` | store | sim |  |
| GET | `/v1/stores/{store_id}/purge-requests` | `controlplane.modulePurges.list` | List data purge requests |  | `controlplane.modules.purge` | store |  |  |
| POST | `/v1/stores/{store_id}/reactivate` | `stores.stores.reactivate` | Reactivate store |  | `stores.stores.suspend` | platform | sim |  |
| GET | `/v1/stores/{store_id}/roles` | `identity.storeRoles.list` | List store roles |  | `identity.roles.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/roles` | `identity.storeRoles.create` | Create a store role |  | `identity.roles.write` | store | sim |  |
| DELETE | `/v1/stores/{store_id}/roles/{role_name}` | `identity.storeRoles.delete` | Delete a store role |  | `identity.roles.write` | store |  |  |
| PUT | `/v1/stores/{store_id}/roles/{role_name}` | `identity.storeRoles.update` | Edit a store role |  | `identity.roles.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/storefront-appearance/versions` | `brand.storeStorefrontAppearances.list` | Versions of the store's look |  | `brand.storeappearance.read` | store |  |  |
| POST | `/v1/stores/{store_id}/storefront-appearance/versions` | `brand.storeStorefrontAppearances.create` | Save or schedule the store's look |  | `brand.storeappearance.write` | store | sim |  |
| DELETE | `/v1/stores/{store_id}/storefront-appearance/versions/{id}` | `brand.storeStorefrontAppearances.cancel` | Cancel the store's scheduled look |  | `brand.storeappearance.write` | store | sim |  |
| PUT | `/v1/stores/{store_id}/storefront-appearance/versions/{id}` | `brand.storeStorefrontAppearances.update` | Edit the store's scheduled look |  | `brand.storeappearance.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/suspend` | `stores.stores.suspend` | Suspend store |  | `stores.stores.suspend` | platform | sim |  |
| POST | `/v1/stores/{store_id}/unpause` | `stores.stores.unpause` | Unpause store |  | `stores.stores.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/verification` | `stores.storeVerification.get` | Get the store's verified seal |  | `stores.stores.read` | store |  |  |
| POST | `/v1/stores/{store_id}/verification` | `stores.storeVerification.request` | Ask for the verified seal |  | `stores.stores.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/warnings` | `stores.storeWarnings.mine` | List the store's warnings |  | `stores.stores.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/webhooks/deliveries` | `webhooks.deliveries.list` | List deliveries |  | `webhooks.deliveries.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/webhooks/event-types` | `webhooks.eventTypes.list` | List subscribable event types |  | `webhooks.subscriptions.read` | store |  |  |
| GET | `/v1/stores/{store_id}/webhooks/subscriptions` | `webhooks.subscriptions.list` | List subscriptions |  | `webhooks.subscriptions.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/webhooks/subscriptions` | `webhooks.subscriptions.create` | Subscribe an endpoint |  | `webhooks.subscriptions.write` | store | sim |  |
| DELETE | `/v1/stores/{store_id}/webhooks/subscriptions/{subscription_id}` | `webhooks.subscriptions.delete` | Unsubscribe an endpoint |  | `webhooks.subscriptions.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/webhooks/subscriptions/{subscription_id}` | `webhooks.subscriptions.get` | Get a subscription |  | `webhooks.subscriptions.read` | store |  |  |
| GET | `/v1/stores/{store_id}/whatsapp-conversations` | `notifications.whatsappConversations.list` | List the WhatsApp conversations, newest first |  | `notifications.templates.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/whatsapp-conversations/{conversation_id}/messages` | `notifications.whatsappMessages.list` | List every message of a WhatsApp conversation |  | `notifications.templates.read` | store |  |  |
| GET | `/v1/stores/{store_id}/whatsapp-lines` | `notifications.whatsappLines.list` | List the WhatsApp lines that sell in conversations |  | `notifications.templates.read` | store |  |  |
| POST | `/v1/stores/{store_id}/whatsapp-lines` | `notifications.whatsappLines.create` | Add a WhatsApp line that sells in conversations |  | `notifications.templates.write` | store | sim |  |
| DELETE | `/v1/stores/{store_id}/whatsapp-lines/{line_id}` | `notifications.whatsappLines.delete` | Remove a WhatsApp line with its conversations |  | `notifications.templates.write` | store |  |  |
| POST | `/v1/verifications` | `identity.verifications.start` | Send a confirmation code | sim |  |  |  |  |
| POST | `/v1/verifications/{verification_id}/confirm` | `identity.verifications.confirm` | Confirm a code | sim |  |  |  |  |
| GET | `/v1/whatsapp-inbound/{line_id}` | `notifications.whatsappInbound.verify` | Answer the Cloud API's webhook check | sim |  |  |  |  |
| POST | `/v1/whatsapp-inbound/{line_id}` | `notifications.whatsappInbound.receive` | Receive a buyer's WhatsApp message | sim |  |  |  |  |

## commerce-api (345 operações)

| Método | Caminho | Operação | Resumo | Sem token | Permissão | Escopo | Idem. | Pág. |
|---|---|---|---|---|---|---|---|---|
| GET | `/v1/cart-recovery/metrics` | `carts.recoveryMetrics.platform` | Count abandoned-cart notices across stores |  | `carts.recovery.read` | platform |  | sim |
| GET | `/v1/channels` | `channels.channels.list` | List marketplace channels |  | `channels.channels.read` | platform |  | sim |
| POST | `/v1/channels` | `channels.channels.create` | Create a marketplace channel |  | `channels.channels.write` | platform | sim |  |
| GET | `/v1/channels/{channel_id}` | `channels.channels.get` | Get a marketplace channel |  | `channels.channels.read` | platform |  |  |
| POST | `/v1/channels/{channel_id}/activate` | `channels.channels.activate` | Activate a marketplace channel |  | `channels.channels.write` | platform | sim |  |
| POST | `/v1/channels/{channel_id}/deactivate` | `channels.channels.deactivate` | Deactivate a marketplace channel |  | `channels.channels.write` | platform | sim |  |
| GET | `/v1/health/liveness` | `health.liveness.get` | Get liveness | sim |  |  |  |  |
| GET | `/v1/health/readiness` | `health.readiness.get` | Get readiness | sim |  |  |  |  |
| GET | `/v1/marketplace/browse` | `listings.browse.list` | Browse the marketplace with filters, sort and facets | sim |  |  |  | sim |
| GET | `/v1/marketplace/listings` | `listings.feed.list` | Browse the whole marketplace | sim |  |  |  | sim |
| GET | `/v1/marketplace/products` | `marketplace.products.list` | Read the cards of a marketplace page | sim |  |  |  |  |
| GET | `/v1/marketplace/search` | `listings.search.list` | Search the whole marketplace | sim |  |  |  | sim |
| GET | `/v1/marketplace/search-intent` | `assist.searchIntent.get` | Interpret a buyer's search | sim |  |  |  |  |
| POST | `/v1/marketplace/search-misses` | `listings.searchMisses.create` | Contar uma busca sem resultado | sim |  |  |  |  |
| POST | `/v1/marketplace/sponsored-events` | `ads.events.create` | Count an impression or a click on a sponsored product | sim |  |  |  |  |
| GET | `/v1/marketplace/stores` | `listings.shops.browse` | Browse the shops of the marketplace with filters, sort and facets | sim |  |  |  | sim |
| GET | `/v1/marketplace/stores/{store_id}/listings` | `listings.shelves.list` | Browse one store in the marketplace | sim |  |  |  |  |
| GET | `/v1/marketplace/stores/{store_id}/products/{product_id}/also-bought` | `listings.alsoBought.list` | What the buyers of a product also bought | sim |  |  |  | sim |
| GET | `/v1/marketplace/stores/{store_id}/products/{product_id}/offers` | `listings.offers.list` | Every store's offer of the same product | sim |  |  |  |  |
| POST | `/v1/marketplace/stores/{store_id}/sponsored-carts` | `ads.cartLinks.create` | Tie a visitor's cart to the visitor's sponsored clicks | sim |  |  |  |  |
| GET | `/v1/my-alerts` | `alerts.mine.list` | List my stock and price alerts |  | `alerts.mine.read` | platform |  | sim |
| POST | `/v1/my-alerts/{alert_id}/cancel` | `alerts.mine.cancel` | Cancel my alert |  | `alerts.mine.write` | platform | sim |  |
| GET | `/v1/my-bookings` | `catalog.myBookings.list` | Minhas reservas |  | `catalog.bookings.read` | platform |  |  |
| POST | `/v1/my-bookings/{booking_id}/cancel` | `catalog.myBookings.cancel` | Cancelar minha reserva |  | `catalog.bookings.write` | platform | sim |  |
| GET | `/v1/my-favorites` | `reviews.myFavorites.list` | List my favourites |  | `reviews.favorites.write` | platform |  |  |
| DELETE | `/v1/my-favorites/{product_id}` | `reviews.myFavorites.remove` | Drop a product |  | `reviews.favorites.write` | platform | sim |  |
| PUT | `/v1/my-favorites/{product_id}` | `reviews.myFavorites.add` | Keep a product |  | `reviews.favorites.write` | platform | sim |  |
| DELETE | `/v1/my-fittings/{fitting_id}` | `catalog.myFittings.delete` | Delete my photo and the generated image now |  | `catalog.fittings.write` | platform | sim |  |
| GET | `/v1/my-fittings/{fitting_id}` | `catalog.myFittings.get` | Read my apparel try-on, while it is kept |  | `catalog.fittings.read` | platform |  |  |
| GET | `/v1/my-group-buys` | `catalog.myGroupBuys.list` | Minhas adesões a compras em grupo |  | `catalog.group_buys.read` | platform |  |  |
| POST | `/v1/my-purchases/{order_id}/attachments` | `media.myAttachments.create` | Request an upload about my purchase |  | `media.attachments.write` | platform | sim |  |
| GET | `/v1/my-purchases/{order_id}/attachments/{media_id}` | `media.myAttachments.get` | Read my file about my purchase |  | `media.attachments.read` | platform |  |  |
| POST | `/v1/my-purchases/{order_id}/attachments/{media_id}/finalize` | `media.myAttachments.finalize` | Finalize an upload about my purchase |  | `media.attachments.write` | platform | sim |  |
| GET | `/v1/my-trade-ins` | `catalog.myTradeIns.list` | Minhas ofertas de troca |  | `catalog.trade_ins.read` | platform |  |  |
| POST | `/v1/my-trade-ins/{trade_in_id}/cancel` | `catalog.myTradeIns.cancel` | Retirar uma oferta de troca pendente |  | `catalog.trade_ins.write` | platform | sim |  |
| GET | `/v1/my-wishlists` | `reviews.myWishlists.list` | List my wishlists |  | `reviews.favorites.write` | platform |  |  |
| POST | `/v1/my-wishlists` | `reviews.myWishlists.create` | Create a wishlist |  | `reviews.favorites.write` | platform | sim |  |
| DELETE | `/v1/my-wishlists/{wishlist_id}` | `reviews.myWishlists.delete` | Delete a wishlist |  | `reviews.favorites.write` | platform | sim |  |
| GET | `/v1/my-wishlists/{wishlist_id}` | `reviews.myWishlists.get` | Get a wishlist |  | `reviews.favorites.write` | platform |  |  |
| PATCH | `/v1/my-wishlists/{wishlist_id}` | `reviews.myWishlists.update` | Rename or share a wishlist |  | `reviews.favorites.write` | platform | sim |  |
| DELETE | `/v1/my-wishlists/{wishlist_id}/products/{product_id}` | `reviews.myWishlists.removeItem` | Remove a product from a wishlist |  | `reviews.favorites.write` | platform | sim |  |
| PUT | `/v1/my-wishlists/{wishlist_id}/products/{product_id}` | `reviews.myWishlists.addItem` | Add a product to a wishlist |  | `reviews.favorites.write` | platform | sim |  |
| GET | `/v1/platform/ads/campaigns` | `ads.platformCampaigns.list` | List every store's campaigns |  | `ads.campaigns.read` | platform |  | sim |
| GET | `/v1/platform/ads/campaigns/{campaign_id}` | `ads.platformCampaigns.get` | Read any store's campaign |  | `ads.campaigns.read` | platform |  |  |
| POST | `/v1/platform/ads/campaigns/{campaign_id}/approve` | `ads.platformCampaigns.approve` | Approve a campaign under review |  | `ads.campaigns.suspend` | platform | sim |  |
| POST | `/v1/platform/ads/campaigns/{campaign_id}/reinstate` | `ads.platformCampaigns.reinstate` | Lift the platform's suspension of a campaign |  | `ads.campaigns.suspend` | platform | sim |  |
| POST | `/v1/platform/ads/campaigns/{campaign_id}/reject` | `ads.platformCampaigns.reject` | Reject a campaign under review |  | `ads.campaigns.suspend` | platform | sim |  |
| POST | `/v1/platform/ads/campaigns/{campaign_id}/suspend` | `ads.platformCampaigns.suspend` | Suspend a store's campaign (platform) |  | `ads.campaigns.suspend` | platform | sim |  |
| GET | `/v1/platform/ads/charges` | `ads.platformCharges.list` | List every store's ad charges |  | `ads.campaigns.read` | platform |  | sim |
| GET | `/v1/platform/ads/charges/{charge_id}` | `ads.platformCharges.get` | Read an ad charge |  | `ads.campaigns.read` | platform |  |  |
| POST | `/v1/platform/ads/charges/{charge_id}/refund` | `ads.platformCharges.refund` | Refund an ad charge to its store |  | `ads.settings.manage` | platform | sim |  |
| GET | `/v1/platform/ads/settings` | `ads.settings.get` | Read the sponsored products configuration |  | `ads.settings.read` | platform |  |  |
| PUT | `/v1/platform/ads/settings` | `ads.settings.put` | Save the sponsored products configuration |  | `ads.settings.manage` | platform | sim |  |
| PUT | `/v1/platform/affiliate-codes/{code}/active` | `affiliates.platformProgrammes.setCodeActive` | Turn a referral code off or back on |  | `affiliates.programmes.write` | platform | sim |  |
| DELETE | `/v1/platform/affiliate-members/{member_id}` | `affiliates.platformProgrammes.removeMember` | Remove an affiliate |  | `affiliates.programmes.write` | platform | sim |  |
| GET | `/v1/platform/affiliate-members/{member_id}/codes` | `affiliates.platformProgrammes.codes` | List an affiliate's codes |  | `affiliates.programmes.read` | platform |  |  |
| POST | `/v1/platform/affiliate-members/{member_id}/codes` | `affiliates.platformProgrammes.addCode` | Give a platform affiliate a code |  | `affiliates.programmes.write` | platform | sim |  |
| POST | `/v1/platform/affiliate-members/{member_id}/referrals/{store_id}` | `affiliates.platformProgrammes.referStore` | Record a merchant an affiliate brought |  | `affiliates.programmes.write` | platform | sim |  |
| GET | `/v1/platform/affiliate-members/{member_id}/statement` | `affiliates.platformCommissions.statement` | Statement of a platform affiliate |  | `affiliates.commissions.read` | platform |  |  |
| GET | `/v1/platform/affiliate-programmes` | `affiliates.platformProgrammes.list` | List platform affiliate programmes |  | `affiliates.programmes.read` | platform |  | sim |
| POST | `/v1/platform/affiliate-programmes` | `affiliates.platformProgrammes.create` | Create a platform affiliate programme |  | `affiliates.programmes.write` | platform | sim |  |
| PUT | `/v1/platform/affiliate-programmes/{programme_id}` | `affiliates.platformProgrammes.update` | Edit an affiliate programme's terms |  | `affiliates.programmes.write` | platform | sim |  |
| PUT | `/v1/platform/affiliate-programmes/{programme_id}/active` | `affiliates.platformProgrammes.setActive` | Pause or resume an affiliate programme |  | `affiliates.programmes.write` | platform | sim |  |
| GET | `/v1/platform/affiliate-programmes/{programme_id}/members` | `affiliates.platformProgrammes.members` | List a platform programme's affiliates |  | `affiliates.programmes.read` | platform |  | sim |
| POST | `/v1/platform/affiliate-programmes/{programme_id}/members` | `affiliates.platformProgrammes.addMember` | Enrol a platform affiliate |  | `affiliates.programmes.write` | platform | sim |  |
| GET | `/v1/platform/affiliate-programmes/{programme_id}/referrals` | `affiliates.platformProgrammes.referrals` | List a programme's referrals |  | `affiliates.programmes.read` | platform |  |  |
| GET | `/v1/platform/brand-cleanup` | `catalog.brandClusters.list` | Agrupa os textos de marca parecidos |  | `catalog.brands.read` | platform |  | sim |
| POST | `/v1/platform/brand-cleanup` | `catalog.brandClusters.apply` | Cria e une as marcas dos grupos |  | `catalog.brands.write` | platform | sim |  |
| POST | `/v1/platform/brand-cleanup/backfill` | `catalog.brands.backfill` | Liga os produtos às marcas |  | `catalog.brands.write` | platform | sim |  |
| GET | `/v1/platform/brands` | `catalog.brands.list` | Lista as marcas do cadastro |  | `catalog.brands.read` | platform |  | sim |
| POST | `/v1/platform/brands` | `catalog.brands.create` | Cria uma marca |  | `catalog.brands.write` | platform | sim |  |
| POST | `/v1/platform/brands/import` | `catalog.brands.import` | Importa marcas em massa |  | `catalog.brands.write` | platform | sim |  |
| GET | `/v1/platform/brands/{brand_id}` | `catalog.brands.get` | Lê uma marca |  | `catalog.brands.read` | platform |  |  |
| PUT | `/v1/platform/brands/{brand_id}` | `catalog.brands.edit` | Edita uma marca |  | `catalog.brands.write` | platform | sim |  |
| POST | `/v1/platform/brands/{brand_id}/approve` | `catalog.brands.approve` | Aprova a marca sugerida |  | `catalog.brands.write` | platform | sim |  |
| POST | `/v1/platform/brands/{brand_id}/merge` | `catalog.brands.merge` | Une a marca a outra |  | `catalog.brands.write` | platform | sim |  |
| POST | `/v1/platform/brands/{brand_id}/reject` | `catalog.brands.reject` | Recusa a marca sugerida |  | `catalog.brands.write` | platform | sim |  |
| GET | `/v1/platform/favorites` | `reviews.platformFavorites.list` | List the most kept products |  | `reviews.favorites.read` | platform |  | sim |
| GET | `/v1/platform/i18n/glossary` | `i18n.platformGlossary.list` | Platform glossary |  | `i18n.settings.read` | platform |  |  |
| POST | `/v1/platform/i18n/glossary` | `i18n.platformGlossary.add` | Add a platform glossary term |  | `i18n.settings.write` | platform | sim |  |
| DELETE | `/v1/platform/i18n/glossary/{term_id}` | `i18n.platformGlossary.delete` | Remove a platform glossary term |  | `i18n.settings.write` | platform | sim |  |
| GET | `/v1/platform/i18n/review-queue` | `i18n.platformQueue.list` | Global review queue of translations |  | `i18n.settings.read` | platform |  | sim |
| GET | `/v1/platform/i18n/settings` | `i18n.platformSettings.get` | Languages and translation settings of the platform |  | `i18n.settings.read` | platform |  |  |
| PUT | `/v1/platform/i18n/settings` | `i18n.platformSettings.update` | Set the languages and translation settings of the platform |  | `i18n.settings.write` | platform | sim |  |
| GET | `/v1/platform/i18n/sources` | `i18n.platformSources.list` | The saved pt-BR texts of a global entity |  | `i18n.translations.read` | platform |  |  |
| PUT | `/v1/platform/i18n/sources` | `i18n.platformSources.save` | Record the pt-BR text of a global entity's fields |  | `i18n.translations.write` | platform | sim |  |
| POST | `/v1/platform/i18n/translate` | `i18n.platformTranslations.request` | Queue machine translation of a global entity now |  | `i18n.translations.write` | platform | sim |  |
| POST | `/v1/platform/i18n/translate-catalog` | `i18n.platformCatalog.translate` | Queue machine translation of all global content |  | `i18n.translations.write` | platform | sim |  |
| GET | `/v1/platform/i18n/translations` | `i18n.platformTranslations.list` | Translations of global content, with their pt-BR source |  | `i18n.translations.read` | platform |  | sim |
| PUT | `/v1/platform/i18n/translations` | `i18n.platformTranslations.edit` | Write a translation of global content by hand |  | `i18n.translations.write` | platform | sim |  |
| POST | `/v1/platform/i18n/translations/review` | `i18n.platformTranslations.review` | Submit, approve or reject translations of global content |  | `i18n.translations.review` | platform | sim |  |
| GET | `/v1/platform/i18n/usage` | `i18n.platformUsage.list` | Machine translation characters and cost per store, provider and month |  | `i18n.settings.read` | platform |  |  |
| GET | `/v1/platform/marketplace/catalogue/master-products` | `listings.masterProducts.list` | Canonical products |  | `listings.catalogue.read` | platform |  | sim |
| GET | `/v1/platform/marketplace/catalogue/match-candidates` | `listings.matchCandidates.list` | The matching queue |  | `listings.catalogue.read` | platform |  | sim |
| POST | `/v1/platform/marketplace/catalogue/match-candidates/{candidate_id}/accept` | `listings.matchCandidates.accept` | Accept a match |  | `listings.catalogue.write` | platform | sim |  |
| POST | `/v1/platform/marketplace/catalogue/match-candidates/{candidate_id}/reject` | `listings.matchCandidates.reject` | Reject a match |  | `listings.catalogue.write` | platform | sim |  |
| POST | `/v1/platform/marketplace/catalogue/match-candidates/{candidate_id}/undo` | `listings.matchCandidates.undo` | Undo a match decision |  | `listings.catalogue.write` | platform | sim |  |
| POST | `/v1/platform/marketplace/catalogue/offers/{store_id}/{product_id}/link` | `listings.offerLinks.link` | Link a product to a canonical product |  | `listings.catalogue.write` | platform | sim |  |
| POST | `/v1/platform/marketplace/catalogue/offers/{store_id}/{product_id}/unlink` | `listings.offerLinks.unlink` | Take a product out of its canonical product |  | `listings.catalogue.write` | platform | sim |  |
| DELETE | `/v1/platform/marketplace/catalogue/settings` | `listings.catalogueSettings.reset` | Go back to the platform defaults |  | `listings.catalogue.write` | platform | sim |  |
| GET | `/v1/platform/marketplace/catalogue/settings` | `listings.catalogueSettings.get` | The canonical catalogue settings |  | `listings.catalogue.read` | platform |  |  |
| PUT | `/v1/platform/marketplace/catalogue/settings` | `listings.catalogueSettings.update` | Set the canonical catalogue settings |  | `listings.catalogue.write` | platform | sim |  |
| GET | `/v1/platform/marketplace/ranking` | `listings.ranking.get` | The default order of the marketplace browse |  | `listings.ranking.read` | platform |  |  |
| PUT | `/v1/platform/marketplace/ranking` | `listings.ranking.update` | Set the default order of the marketplace browse |  | `listings.ranking.write` | platform | sim |  |
| GET | `/v1/platform/marketplace/search-misses` | `listings.searchMisses.report` | O que a cidade procura e não encontra |  | `listings.ranking.read` | platform |  | sim |
| GET | `/v1/platform/price-lists` | `pricing.platformPriceLists.list` | List the price lists of every store |  | `pricing.price_lists.read` | platform |  | sim |
| GET | `/v1/platform/products` | `catalog.platformProducts.list` | List the products of every store |  | `catalog.products.read` | platform |  | sim |
| GET | `/v1/platform/promotions` | `promotions.platformPromotions.list` | List the promotions of every store |  | `promotions.promotions.read` | platform |  | sim |
| GET | `/v1/platform/questions` | `reviews.platformQuestions.list` | List the questions of every store |  | `reviews.questions.read` | platform |  | sim |
| GET | `/v1/platform/reputation` | `reviews.reputation.rank` | Seller reputation ranking |  | `reviews.reviews.read` | platform |  | sim |
| GET | `/v1/platform/reviews` | `reviews.platformReviews.list` | List the reviews of every store |  | `reviews.reviews.read` | platform |  | sim |
| GET | `/v1/platform/stock-positions` | `inventory.platformStock.list` | List the stock of every store |  | `inventory.stock.read` | platform |  | sim |
| GET | `/v1/public/brand` | `brand.publicBrand.get` | The platform brand | sim |  |  |  |  |
| GET | `/v1/public/i18n` | `i18n.publicConfig.get` | Languages the storefront offers | sim |  |  |  |  |
| GET | `/v1/public/i18n/stores/{store_id}/texts` | `i18n.publicTexts.list` | Approved translations of a store's entities | sim |  |  |  |  |
| GET | `/v1/public/storefront-appearance` | `brand.publicStorefrontAppearance.get` | The look a storefront shows now | sim |  |  |  |  |
| GET | `/v1/storefronts` | `storefront.shops.list` | The shops of the marketplace | sim |  |  |  | sim |
| GET | `/v1/storefronts/brands` | `storefront.brands.list` | Marcas ativas | sim |  |  |  | sim |
| GET | `/v1/storefronts/brands/{slug}` | `storefront.brands.get` | Uma marca pelo endereço | sim |  |  |  |  |
| GET | `/v1/storefronts/by-handle/{handle}` | `storefront.handles.get` | One shop of the marketplace, by its handle | sim |  |  |  |  |
| GET | `/v1/storefronts/stores/{store_id}/products/{product_id}/group-buys` | `storefront.groupBuys.list` | Compras em grupo abertas de um produto | sim |  |  |  |  |
| GET | `/v1/storefronts/stores/{store_id}/products/{product_id}/reviews` | `storefront.productReviews.list` | Avaliações publicadas de um produto | sim |  |  |  |  |
| GET | `/v1/storefronts/stores/{store_id}/products/{product_id}/sale-terms` | `storefront.saleTerms.get` | Atacado, estado do item e troca de um produto | sim |  |  |  |  |
| GET | `/v1/storefronts/stores/{store_id}/products/{product_id}/service-slots` | `storefront.serviceSlots.list` | Horários livres de um serviço | sim |  |  |  |  |
| GET | `/v1/storefronts/stores/{store_id}/review-form` | `storefront.reviewForm.get` | O que o formulário de avaliação pede nesta loja | sim |  |  |  |  |
| GET | `/v1/storefronts/stores/{store_id}/review-photos/{media_id}` | `storefront.reviewPhotos.get` | Foto pública de uma avaliação | sim |  |  |  |  |
| GET | `/v1/storefronts/wishlists/{token}` | `storefront.wishlists.get` | A shared wishlist | sim |  |  |  |  |
| GET | `/v1/storefronts/{store_id}` | `storefront.shops.get` | One shop of the marketplace | sim |  |  |  |  |
| GET | `/v1/storefronts/{store_id}/alert-settings` | `storefront.alertSettings.get` | Which stock and price alerts the shop front offers | sim |  |  |  |  |
| POST | `/v1/storefronts/{store_id}/alerts` | `alerts.mine.watch` | Ask to be told when a variant is back in stock or its price drops |  | `alerts.mine.write` | store | sim |  |
| GET | `/v1/storefronts/{store_id}/apparel-fitting-settings` | `catalog.myFittings.settings` | Whether the store offers apparel try-on by photo, and for how long it keeps the photo |  | `catalog.fittings.read` | store |  |  |
| POST | `/v1/storefronts/{store_id}/carts` | `storefront.carts.create` | Start a cart | sim |  |  |  |  |
| GET | `/v1/storefronts/{store_id}/carts/{cart_id}` | `storefront.carts.get` | Read a cart | sim |  |  |  |  |
| POST | `/v1/storefronts/{store_id}/carts/{cart_id}/claim` | `carts.carts.claim` | Make a cart mine |  | `carts.mine.use` | store | sim |  |
| PUT | `/v1/storefronts/{store_id}/carts/{cart_id}/coupon` | `storefront.cartCoupon.set` | Present a coupon | sim |  |  |  |  |
| PUT | `/v1/storefronts/{store_id}/carts/{cart_id}/delivery` | `storefront.cartDelivery.set` | Say where the cart goes | sim |  |  |  |  |
| PUT | `/v1/storefronts/{store_id}/carts/{cart_id}/items/{variant_id}` | `storefront.cartItems.set` | Put a variant in a cart | sim |  |  |  |  |
| POST | `/v1/storefronts/{store_id}/carts/{cart_id}/referral` | `affiliates.touches.create` | Record the referral code a cart arrived with | sim |  |  |  |  |
| GET | `/v1/storefronts/{store_id}/categories` | `storefront.categories.list` | The menu of a shop | sim |  |  |  |  |
| POST | `/v1/storefronts/{store_id}/group-buys/{group_buy_id}/join` | `catalog.myGroupBuys.join` | Entrar numa compra em grupo |  | `catalog.group_buys.write` | store | sim |  |
| POST | `/v1/storefronts/{store_id}/group-buys/{group_buy_id}/withdraw` | `catalog.myGroupBuys.withdraw` | Sair de uma compra em grupo aberta |  | `catalog.group_buys.write` | store | sim |  |
| GET | `/v1/storefronts/{store_id}/installments` | `storefront.installments.quote` | Installment table of a shop | sim |  |  |  |  |
| GET | `/v1/storefronts/{store_id}/lives` | `storefront.lives.list` | The shop's live agenda | sim |  |  |  |  |
| GET | `/v1/storefronts/{store_id}/lives/{live_id}` | `storefront.lives.get` | A live with its pinned products | sim |  |  |  |  |
| POST | `/v1/storefronts/{store_id}/lives/{live_id}/events` | `storefront.lives.track` | Count a view, a click or a cart addition on a live | sim |  |  |  |  |
| GET | `/v1/storefronts/{store_id}/products` | `storefront.products.list` | Browse a shop | sim |  |  |  | sim |
| GET | `/v1/storefronts/{store_id}/products/{product_id}` | `storefront.products.get` | Read a product | sim |  |  |  |  |
| POST | `/v1/storefronts/{store_id}/products/{product_id}/apparel-fittings` | `catalog.myFittings.create` | Try a garment on my photo |  | `catalog.fittings.write` | store | sim |  |
| GET | `/v1/storefronts/{store_id}/products/{product_id}/questions` | `storefront.productQuestions.list` | List a product's answered questions | sim |  |  |  |  |
| POST | `/v1/storefronts/{store_id}/products/{product_id}/trade-ins` | `catalog.myTradeIns.create` | Oferecer um item usado na troca |  | `catalog.trade_ins.write` | store | sim |  |
| GET | `/v1/storefronts/{store_id}/reputation` | `storefront.reputation.get` | Reputation of a shop | sim |  |  |  |  |
| GET | `/v1/storefronts/{store_id}/seo-settings` | `storefront.seoSettings.get` | Whether an old product address of the shop redirects | sim |  |  |  |  |
| GET | `/v1/storefronts/{store_id}/seo/{target_type}/{target_id}` | `storefront.seo.get` | Texto de SEO de uma página da vitrine | sim |  |  |  |  |
| POST | `/v1/storefronts/{store_id}/service-slots/{slot_id}/bookings` | `catalog.myBookings.create` | Reservar um horário |  | `catalog.bookings.write` | store | sim |  |
| GET | `/v1/storefronts/{store_id}/verified` | `storefront.verified.get` | Whether the shop shows the verified seal | sim |  |  |  |  |
| GET | `/v1/stores/{store_id}/ads/campaigns` | `ads.campaigns.list` | List the store's campaigns |  | `ads.campaigns.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/ads/campaigns` | `ads.campaigns.create` | Create a campaign |  | `ads.campaigns.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/ads/campaigns/{campaign_id}` | `ads.campaigns.get` | Read a campaign |  | `ads.campaigns.read` | store |  |  |
| PUT | `/v1/stores/{store_id}/ads/campaigns/{campaign_id}` | `ads.campaigns.update` | Edit a campaign |  | `ads.campaigns.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/ads/campaigns/{campaign_id}/pause` | `ads.campaigns.pause` | Pause a campaign |  | `ads.campaigns.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/ads/campaigns/{campaign_id}/resume` | `ads.campaigns.resume` | Resume a paused campaign |  | `ads.campaigns.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/ads/settings` | `ads.storeSettings.get` | Read the platform's rules for a store's campaigns |  | `ads.campaigns.read` | store |  |  |
| PUT | `/v1/stores/{store_id}/affiliate-codes/{code}/active` | `affiliates.programmes.setCodeActive` | Turn a referral code off or back on |  | `affiliates.programmes.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/affiliate-commissions` | `affiliates.commissions.list` | List affiliate commissions |  | `affiliates.commissions.read` | store |  | sim |
| DELETE | `/v1/stores/{store_id}/affiliate-members/{member_id}` | `affiliates.programmes.removeMember` | Remove an affiliate |  | `affiliates.programmes.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/affiliate-members/{member_id}/codes` | `affiliates.programmes.codes` | List an affiliate's codes |  | `affiliates.programmes.read` | store |  |  |
| POST | `/v1/stores/{store_id}/affiliate-members/{member_id}/codes` | `affiliates.programmes.addCode` | Give an affiliate a code |  | `affiliates.programmes.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/affiliate-members/{member_id}/statement` | `affiliates.commissions.statement` | Statement of one affiliate |  | `affiliates.commissions.read` | store |  |  |
| GET | `/v1/stores/{store_id}/affiliate-programmes` | `affiliates.programmes.list` | List affiliate programmes |  | `affiliates.programmes.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/affiliate-programmes` | `affiliates.programmes.create` | Create an affiliate programme |  | `affiliates.programmes.write` | store | sim |  |
| PUT | `/v1/stores/{store_id}/affiliate-programmes/{programme_id}` | `affiliates.programmes.update` | Edit an affiliate programme's terms |  | `affiliates.programmes.write` | store | sim |  |
| PUT | `/v1/stores/{store_id}/affiliate-programmes/{programme_id}/active` | `affiliates.programmes.setActive` | Pause or resume an affiliate programme |  | `affiliates.programmes.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/affiliate-programmes/{programme_id}/members` | `affiliates.programmes.members` | List a programme's affiliates |  | `affiliates.programmes.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/affiliate-programmes/{programme_id}/members` | `affiliates.programmes.addMember` | Enrol an affiliate |  | `affiliates.programmes.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/affiliate-programmes/{programme_id}/referrals` | `affiliates.programmes.referrals` | List a programme's referrals |  | `affiliates.programmes.read` | store |  |  |
| GET | `/v1/stores/{store_id}/alert-settings` | `alerts.settings.get` | Which stock and price alerts the store offers |  | `alerts.alerts.read` | store |  |  |
| GET | `/v1/stores/{store_id}/alerts` | `alerts.alerts.list` | List the buyers' stock and price alerts |  | `alerts.alerts.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/assist/capabilities` | `assist.capabilities.get` | Get assist capabilities |  | `assist.capabilities.read` | store |  |  |
| GET | `/v1/stores/{store_id}/assist/catalog` | `assist.catalog.search` | Search the product catalogue |  | `assist.catalog.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/assist/catalog/identify` | `assist.catalog.identify` | Identify a product with AI |  | `assist.content.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/assist/catalog/lookup` | `assist.catalog.lookup` | Find a product to register |  | `assist.catalog.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/assist/catalog/{item_id}/draft` | `assist.catalog.draft` | Draft a product from the catalogue |  | `assist.catalog.read` | store |  |  |
| GET | `/v1/stores/{store_id}/assist/catalog/{item_id}/fill` | `assist.catalog.fill` | Fill the form from an entry |  | `assist.catalog.read` | store |  |  |
| GET | `/v1/stores/{store_id}/assist/catalog/{item_id}/prices` | `assist.catalog.prices` | Competitors' prices |  | `assist.catalog.read` | store |  |  |
| POST | `/v1/stores/{store_id}/assist/content` | `assist.content.suggest` | Suggest product content |  | `assist.content.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/assist/photo-drafts` | `assist.photo.draft` | Draft a product from photos |  | `assist.content.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/brands` | `catalog.storeBrands.list` | Marcas que a loja pode usar |  | `catalog.products.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/brands` | `catalog.storeBrands.suggest` | Sugere uma marca nova |  | `catalog.products.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/brands/match` | `catalog.storeBrands.match` | Sugere a marca de um produto |  | `catalog.products.read` | store |  |  |
| GET | `/v1/stores/{store_id}/cart-recovery/metrics` | `carts.recoveryMetrics.get` | Count the store's abandoned-cart notices |  | `carts.recovery.read` | store |  |  |
| GET | `/v1/stores/{store_id}/cart-recovery/notices` | `carts.recoveryNotices.list` | List abandoned-cart notices |  | `carts.recovery.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/cart-recovery/settings` | `carts.recoverySettings.get` | Read the abandoned-cart recovery settings |  | `carts.recovery.read` | store |  |  |
| PUT | `/v1/stores/{store_id}/cart-recovery/settings` | `carts.recoverySettings.set` | Set the abandoned-cart recovery settings |  | `carts.recovery.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/carts` | `carts.carts.list` | List carts |  | `carts.carts.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/carts` | `carts.carts.create` | Create cart |  | `carts.carts.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/carts/{cart_id}` | `carts.carts.get` | Get cart |  | `carts.carts.read` | store |  |  |
| DELETE | `/v1/stores/{store_id}/carts/{cart_id}/coupon` | `carts.coupons.delete` | Withdraw the coupon |  | `carts.carts.write` | store | sim |  |
| PUT | `/v1/stores/{store_id}/carts/{cart_id}/coupon` | `carts.coupons.set` | Present a coupon |  | `carts.carts.write` | store | sim |  |
| DELETE | `/v1/stores/{store_id}/carts/{cart_id}/items/{variant_id}` | `carts.items.delete` | Remove item |  | `carts.carts.write` | store | sim |  |
| PUT | `/v1/stores/{store_id}/carts/{cart_id}/items/{variant_id}` | `carts.items.set` | Set item quantity |  | `carts.carts.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/carts/{cart_id}/merge` | `carts.carts.merge` | Merge another cart into this one |  | `carts.carts.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/catalog/seo-settings` | `catalog.seoSettings.get` | Read whether the store edits search-engine text |  | `catalog.products.read` | store |  |  |
| GET | `/v1/stores/{store_id}/categories` | `catalog.categories.list` | List categories |  | `catalog.products.read` | store |  |  |
| POST | `/v1/stores/{store_id}/categories` | `catalog.categories.create` | Create a category |  | `catalog.products.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/categories/{category_id}/attributes` | `catalog.categoryAttributes.list` | List the attributes of a category |  | `catalog.products.read` | store |  |  |
| POST | `/v1/stores/{store_id}/categories/{category_id}/attributes` | `catalog.categoryAttributes.create` | Add an attribute to a category |  | `catalog.products.write` | store | sim |  |
| DELETE | `/v1/stores/{store_id}/category-attributes/{attribute_id}` | `catalog.categoryAttributes.delete` | Remove an attribute |  | `catalog.products.write` | store | sim |  |
| PUT | `/v1/stores/{store_id}/category-attributes/{attribute_id}` | `catalog.categoryAttributes.update` | Rewrite an attribute |  | `catalog.products.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/category-imports` | `catalog.categories.import` | Import categories |  | `catalog.products.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/channels` | `channels.storeChannels.list` | List the store's channels |  | `channels.channels.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/channels` | `channels.storeChannels.create` | Create a store channel |  | `channels.channels.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/channels/sellable` | `channels.storeChannels.sellable` | List the channels the store may sell on |  | `channels.channels.read` | store |  |  |
| GET | `/v1/stores/{store_id}/channels/{channel_id}` | `channels.storeChannels.get` | Get a store channel |  | `channels.channels.read` | store |  |  |
| POST | `/v1/stores/{store_id}/channels/{channel_id}/activate` | `channels.storeChannels.activate` | Activate a store channel |  | `channels.channels.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/channels/{channel_id}/deactivate` | `channels.storeChannels.deactivate` | Deactivate a store channel |  | `channels.channels.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/counter-sales` | `inventory.counterSales.list` | List counter sales |  | `inventory.counter_sales.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/counter-sales` | `inventory.counterSales.create` | Sell at the counter |  | `inventory.counter_sales.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/group-buys` | `catalog.groupBuys.list` | Compras em grupo da loja |  | `catalog.products.read` | store |  |  |
| POST | `/v1/stores/{store_id}/group-buys/{group_buy_id}/cancel` | `catalog.groupBuys.cancel` | Cancelar uma compra em grupo aberta e estornar as adesões |  | `catalog.products.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/i18n/export` | `i18n.translations.export` | Export the store's translations as CSV or XLIFF 2.0 |  | `i18n.translations.read` | store |  |  |
| GET | `/v1/stores/{store_id}/i18n/glossary` | `i18n.storeGlossary.list` | The store's glossary, with the platform's terms |  | `i18n.translations.read` | store |  |  |
| POST | `/v1/stores/{store_id}/i18n/glossary` | `i18n.storeGlossary.add` | Add a store glossary term |  | `i18n.settings.write` | store | sim |  |
| DELETE | `/v1/stores/{store_id}/i18n/glossary/{term_id}` | `i18n.storeGlossary.delete` | Remove a store glossary term |  | `i18n.settings.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/i18n/import` | `i18n.translations.import` | Import translations from CSV or XLIFF 2.0 |  | `i18n.translations.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/i18n/settings` | `i18n.storeSettings.get` | Languages and translation settings of the store |  | `i18n.translations.read` | store |  |  |
| PUT | `/v1/stores/{store_id}/i18n/settings` | `i18n.storeSettings.update` | Set the store's languages and translation settings |  | `i18n.settings.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/i18n/sources` | `i18n.sources.list` | The saved pt-BR texts of an entity |  | `i18n.translations.read` | store |  |  |
| PUT | `/v1/stores/{store_id}/i18n/sources` | `i18n.sources.save` | Record the pt-BR text of an entity's fields |  | `i18n.translations.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/i18n/translate` | `i18n.translations.request` | Queue machine translation of an entity now |  | `i18n.translations.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/i18n/translate-catalog` | `i18n.catalog.translate` | Queue machine translation of everything the store holds |  | `i18n.translations.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/i18n/translations` | `i18n.translations.list` | The store's translations, with their pt-BR source |  | `i18n.translations.read` | store |  | sim |
| PUT | `/v1/stores/{store_id}/i18n/translations` | `i18n.translations.edit` | Write a translation by hand |  | `i18n.translations.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/i18n/translations/review` | `i18n.translations.review` | Submit, approve or reject translations in bulk |  | `i18n.translations.review` | store | sim |  |
| GET | `/v1/stores/{store_id}/i18n/translations/{translation_id}/versions` | `i18n.translations.versions` | History of a translation |  | `i18n.translations.read` | store |  |  |
| GET | `/v1/stores/{store_id}/lives` | `catalog.lives.list` | List the store's lives |  | `catalog.products.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/lives` | `catalog.lives.create` | Schedule a live |  | `catalog.products.write` | store | sim |  |
| DELETE | `/v1/stores/{store_id}/lives/{live_id}` | `catalog.lives.delete` | Delete a live that is not on air |  | `catalog.products.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/lives/{live_id}` | `catalog.lives.get` | Read a live |  | `catalog.products.read` | store |  |  |
| PUT | `/v1/stores/{store_id}/lives/{live_id}` | `catalog.lives.update` | Edit a live |  | `catalog.products.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/lives/{live_id}/status` | `catalog.lives.move` | Start, end or cancel a live |  | `catalog.products.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/media` | `media.objects.list` | List media |  | `media.objects.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/media/imports` | `media.imports.create` | Import a picture by its address |  | `media.objects.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/media/intents` | `media.intents.create` | Request an upload |  | `media.objects.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/media/renditions/regenerate` | `media.renditions.regenerateStore` | Regenerate the renditions of every image of the store |  | `media.objects.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/media/usage` | `media.usage.get` | Get media storage usage |  | `media.objects.read` | store |  |  |
| GET | `/v1/stores/{store_id}/media/{media_id}` | `media.objects.get` | Get media |  | `media.objects.read` | store |  |  |
| POST | `/v1/stores/{store_id}/media/{media_id}/archive` | `media.objects.archive` | Archive media |  | `media.objects.publish` | store | sim |  |
| POST | `/v1/stores/{store_id}/media/{media_id}/delete` | `media.objects.delete` | Delete media |  | `media.objects.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/media/{media_id}/finalize` | `media.objects.finalize` | Finalize an upload |  | `media.objects.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/media/{media_id}/publish` | `media.objects.publish` | Publish media |  | `media.objects.publish` | store | sim |  |
| GET | `/v1/stores/{store_id}/media/{media_id}/renditions` | `media.renditions.get` | Get the renditions of an image |  | `media.objects.read` | store |  |  |
| PUT | `/v1/stores/{store_id}/media/{media_id}/renditions/focal-point` | `media.renditions.setFocalPoint` | Set the focal point of an image |  | `media.objects.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/media/{media_id}/renditions/regenerate` | `media.renditions.regenerate` | Regenerate the renditions of an image |  | `media.objects.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/my-questions` | `reviews.myQuestions.list` | List my questions |  | `reviews.mine.write` | store |  |  |
| POST | `/v1/stores/{store_id}/my-questions` | `reviews.myQuestions.ask` | Ask about a product |  | `reviews.mine.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/my-questions/{question_id}/withdraw` | `reviews.myQuestions.withdraw` | Withdraw my question |  | `reviews.mine.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/my-reviews` | `reviews.myReviews.list` | List my reviews |  | `reviews.mine.write` | store |  |  |
| POST | `/v1/stores/{store_id}/my-reviews` | `reviews.myReviews.submit` | Review a product I received |  | `reviews.mine.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/my-reviews/{review_id}/withdraw` | `reviews.myReviews.withdraw` | Withdraw my review |  | `reviews.mine.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/price-imports` | `pricing.priceEntries.import` | Import prices |  | `pricing.price_lists.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/price-lists` | `pricing.priceLists.list` | List price lists |  | `pricing.price_lists.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/price-lists` | `pricing.priceLists.create` | Create price list |  | `pricing.price_lists.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/price-lists/{price_list_id}` | `pricing.priceLists.get` | Get price list |  | `pricing.price_lists.read` | store |  |  |
| PATCH | `/v1/stores/{store_id}/price-lists/{price_list_id}` | `pricing.priceLists.update` | Update price list |  | `pricing.price_lists.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/price-lists/{price_list_id}/activate` | `pricing.priceLists.activate` | Activate price list |  | `pricing.price_lists.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/price-lists/{price_list_id}/archive` | `pricing.priceLists.archive` | Archive price list |  | `pricing.price_lists.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/price-lists/{price_list_id}/entries` | `pricing.priceEntries.list` | List prices |  | `pricing.price_lists.read` | store |  | sim |
| DELETE | `/v1/stores/{store_id}/price-lists/{price_list_id}/entries/{variant_id}` | `pricing.priceEntries.delete` | Remove price |  | `pricing.price_lists.write` | store | sim |  |
| PUT | `/v1/stores/{store_id}/price-lists/{price_list_id}/entries/{variant_id}` | `pricing.priceEntries.set` | Set price |  | `pricing.price_lists.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/price-quotes` | `pricing.quotes.create` | Quote prices |  | `pricing.quotes.create` | store |  |  |
| GET | `/v1/stores/{store_id}/product-exports` | `catalog.exports.get` | Export products |  | `catalog.products.read` | store |  |  |
| POST | `/v1/stores/{store_id}/product-imports` | `catalog.imports.create` | Import products |  | `catalog.products.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/product-imports/template` | `catalog.imports.template` | Get the import model |  | `catalog.products.read` | store |  |  |
| GET | `/v1/stores/{store_id}/products` | `catalog.products.list` | List products |  | `catalog.products.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/products` | `catalog.products.create` | Create product |  | `catalog.products.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/products/register` | `catalog.products.register` | Register a product in one step |  | `catalog.products.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/products/{product_id}` | `catalog.products.get` | Get product |  | `catalog.products.read` | store |  |  |
| PATCH | `/v1/stores/{store_id}/products/{product_id}` | `catalog.products.update` | Update product |  | `catalog.products.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/products/{product_id}/archive` | `catalog.products.archive` | Archive product |  | `catalog.products.publish` | store | sim |  |
| GET | `/v1/stores/{store_id}/products/{product_id}/attributes` | `catalog.productAttributes.get` | Read the attributes of a product |  | `catalog.products.read` | store |  |  |
| PUT | `/v1/stores/{store_id}/products/{product_id}/attributes` | `catalog.productAttributes.set` | Set the attributes of a product |  | `catalog.products.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/products/{product_id}/brand` | `catalog.productBrand.get` | Marca do cadastro ligada ao produto |  | `catalog.products.read` | store |  |  |
| PUT | `/v1/stores/{store_id}/products/{product_id}/brand` | `catalog.productBrand.set` | Liga o produto a uma marca |  | `catalog.products.write` | store | sim |  |
| PUT | `/v1/stores/{store_id}/products/{product_id}/categories` | `catalog.productCategories.set` | Set the categories of a product |  | `catalog.products.write` | store | sim |  |
| PUT | `/v1/stores/{store_id}/products/{product_id}/condition` | `catalog.itemCondition.put` | Grava o estado do item (novo, seminovo, usado, recondicionado) |  | `catalog.products.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/products/{product_id}/group-buys` | `catalog.groupBuys.create` | Abrir uma compra em grupo |  | `catalog.products.write` | store | sim |  |
| PUT | `/v1/stores/{store_id}/products/{product_id}/images` | `catalog.images.set` | Set the gallery of a product |  | `catalog.products.write` | store | sim |  |
| PUT | `/v1/stores/{store_id}/products/{product_id}/offer` | `catalog.offer.set` | Set price and stock |  | `catalog.products.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/products/{product_id}/price-suggestion` | `listings.priceSuggestion.get` | Preço sugerido de um produto da loja |  | `listings.prices.read` | store |  |  |
| POST | `/v1/stores/{store_id}/products/{product_id}/publish` | `catalog.products.publish` | Publish product |  | `catalog.products.publish` | store | sim |  |
| GET | `/v1/stores/{store_id}/products/{product_id}/reviews` | `reviews.productReviews.list` | List a product's published reviews |  | `reviews.reviews.read` | store |  |  |
| GET | `/v1/stores/{store_id}/products/{product_id}/service-slots` | `catalog.serviceSlots.list` | Horários da agenda de um serviço |  | `catalog.products.read` | store |  |  |
| POST | `/v1/stores/{store_id}/products/{product_id}/service-slots` | `catalog.serviceSlots.create` | Abrir um horário na agenda de um serviço |  | `catalog.products.write` | store | sim |  |
| DELETE | `/v1/stores/{store_id}/products/{product_id}/try-on` | `catalog.productTryOn.delete` | Remove the try-on of a product |  | `catalog.products.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/products/{product_id}/try-on` | `catalog.productTryOn.get` | Read the try-on settings of a product |  | `catalog.products.read` | store |  |  |
| PUT | `/v1/stores/{store_id}/products/{product_id}/try-on` | `catalog.productTryOn.set` | Set the try-on settings of a product |  | `catalog.products.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/products/{product_id}/unpublish` | `catalog.products.unpublish` | Unpublish product |  | `catalog.products.publish` | store | sim |  |
| POST | `/v1/stores/{store_id}/products/{product_id}/variants` | `catalog.variants.create` | Create variant |  | `catalog.products.write` | store | sim |  |
| DELETE | `/v1/stores/{store_id}/products/{product_id}/video` | `catalog.productVideo.delete` | Remove the video of a product |  | `catalog.products.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/products/{product_id}/video` | `catalog.productVideo.get` | Read the video of a product |  | `catalog.products.read` | store |  |  |
| PUT | `/v1/stores/{store_id}/products/{product_id}/video` | `catalog.productVideo.set` | Set the video of a product |  | `catalog.products.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/products/{product_id}/wholesale-tiers` | `catalog.wholesaleTiers.list` | Faixas de preço de atacado de um produto |  | `catalog.products.read` | store |  |  |
| PUT | `/v1/stores/{store_id}/products/{product_id}/wholesale-tiers` | `catalog.wholesaleTiers.put` | Troca as faixas de preço de atacado de um produto |  | `catalog.products.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/promotion-imports` | `promotions.promotions.import` | Import promotions |  | `promotions.promotions.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/promotions` | `promotions.promotions.list` | List promotions |  | `promotions.promotions.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/promotions` | `promotions.promotions.create` | Create a promotion |  | `promotions.promotions.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/promotions/evaluate` | `promotions.evaluations.create` | Explain what promotions would grant a basket |  | `promotions.promotions.read` | store |  |  |
| GET | `/v1/stores/{store_id}/promotions/{promotion_id}` | `promotions.promotions.get` | Get a promotion |  | `promotions.promotions.read` | store |  |  |
| POST | `/v1/stores/{store_id}/promotions/{promotion_id}/activate` | `promotions.promotions.activate` | Activate a promotion |  | `promotions.promotions.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/promotions/{promotion_id}/archive` | `promotions.promotions.archive` | Archive a promotion |  | `promotions.promotions.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/promotions/{promotion_id}/pause` | `promotions.promotions.pause` | Pause a promotion |  | `promotions.promotions.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/question-metrics` | `reviews.questions.metrics` | Question response metrics |  | `reviews.questions.read` | store |  |  |
| GET | `/v1/stores/{store_id}/questions` | `reviews.questions.list` | List questions |  | `reviews.questions.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/questions/{question_id}` | `reviews.questions.get` | Get question |  | `reviews.questions.read` | store |  |  |
| POST | `/v1/stores/{store_id}/questions/{question_id}/answer` | `reviews.questions.answer` | Answer a question |  | `reviews.questions.answer` | store | sim |  |
| POST | `/v1/stores/{store_id}/questions/{question_id}/answer-draft` | `assist.answer.draft` | Draft an answer to a question |  | `assist.content.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/questions/{question_id}/reject` | `reviews.questions.reject` | Reject a question |  | `reviews.questions.moderate` | store | sim |  |
| GET | `/v1/stores/{store_id}/reputation` | `reviews.reputation.get` | Store reputation |  | `reviews.reviews.read` | store |  |  |
| GET | `/v1/stores/{store_id}/reservations/{reservation_id}` | `inventory.reservations.get` | Get reservation |  | `inventory.reservations.read` | store |  |  |
| GET | `/v1/stores/{store_id}/reviews` | `reviews.reviews.list` | List reviews |  | `reviews.reviews.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/reviews` | `reviews.reviews.submit` | Submit a review |  | `reviews.reviews.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/reviews/{review_id}` | `reviews.reviews.get` | Get review |  | `reviews.reviews.read` | store |  |  |
| POST | `/v1/stores/{store_id}/reviews/{review_id}/publish` | `reviews.reviews.publish` | Publish a review |  | `reviews.reviews.moderate` | store | sim |  |
| POST | `/v1/stores/{store_id}/reviews/{review_id}/reject` | `reviews.reviews.reject` | Reject a review |  | `reviews.reviews.moderate` | store | sim |  |
| POST | `/v1/stores/{store_id}/reviews/{review_id}/withdraw` | `reviews.reviews.withdraw` | Withdraw a review |  | `reviews.reviews.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/search` | `search.documents.list` | Search the store's catalogue |  | `search.documents.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/seo/{target_type}/{target_id}` | `catalog.seo.get` | SEO de uma página da loja |  | `catalog.products.read` | store |  |  |
| POST | `/v1/stores/{store_id}/seo/{target_type}/{target_id}/suggestions` | `catalog.seo.suggest` | Sugere o SEO de uma página |  | `catalog.products.read` | store | sim |  |
| PUT | `/v1/stores/{store_id}/seo/{target_type}/{target_id}/{locale}` | `catalog.seo.set` | Escreve o SEO de uma página num idioma |  | `catalog.products.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/service-bookings` | `catalog.bookings.list` | Reservas da agenda da loja |  | `catalog.products.read` | store |  |  |
| POST | `/v1/stores/{store_id}/service-bookings/{booking_id}/decision` | `catalog.bookings.decide` | Confirmar ou recusar uma reserva |  | `catalog.products.write` | store | sim |  |
| DELETE | `/v1/stores/{store_id}/service-slots/{slot_id}` | `catalog.serviceSlots.delete` | Apagar um horário sem reservas |  | `catalog.products.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/stock-availability` | `inventory.availability.check` | Check availability |  | `inventory.stock.read` | store |  |  |
| POST | `/v1/stores/{store_id}/stock-imports` | `inventory.stock.import` | Import stock levels |  | `inventory.stock.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/stock-links` | `channels.stockLinks.list` | List the channel connectors sharing the store's stock |  | `channels.channels.read` | store |  | sim |
| DELETE | `/v1/stores/{store_id}/stock-links/{connector}` | `channels.stockLinks.delete` | Stop sharing the store's stock with a channel connector |  | `channels.channels.write` | store |  |  |
| PUT | `/v1/stores/{store_id}/stock-links/{connector}` | `channels.stockLinks.put` | Share the store's stock with a channel connector |  | `channels.channels.write` | store |  |  |
| GET | `/v1/stores/{store_id}/trade-ins` | `catalog.tradeIns.list` | Ofertas de troca recebidas pela loja |  | `catalog.products.read` | store |  |  |
| POST | `/v1/stores/{store_id}/trade-ins/{trade_in_id}/decision` | `catalog.tradeIns.decide` | Avaliar uma oferta de troca |  | `catalog.products.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/warehouse-imports` | `inventory.warehouses.import` | Import warehouses |  | `inventory.warehouses.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/warehouses` | `inventory.warehouses.list` | List warehouses |  | `inventory.warehouses.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/warehouses` | `inventory.warehouses.create` | Create warehouse |  | `inventory.warehouses.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/warehouses/{warehouse_id}/stock-adjustments` | `inventory.stockAdjustments.create` | Adjust stock |  | `inventory.stock.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/warehouses/{warehouse_id}/stock-position-exports` | `inventory.stockPositions.export` | Export stock positions |  | `inventory.stock.read` | store |  |  |
| GET | `/v1/stores/{store_id}/warehouses/{warehouse_id}/stock-positions` | `inventory.stockPositions.list` | List stock positions |  | `inventory.stock.read` | store |  | sim |

## transaction-api (488 operações)

| Método | Caminho | Operação | Resumo | Sem token | Permissão | Escopo | Idem. | Pág. |
|---|---|---|---|---|---|---|---|---|
| POST | `/v1/chat-replies/{channel_id}` | `orders.chatReplies.receive` | Receive a chat channel's reply | sim |  |  |  |  |
| GET | `/v1/commissions/refund-rules` | `commissions.refundRules.list` | Listar regras globais de devolução da taxa |  | `commissions.refund_rules.read` | platform |  | sim |
| POST | `/v1/commissions/refund-rules` | `commissions.refundRules.create` | Criar regra global de devolução da taxa |  | `commissions.refund_rules.manage` | platform | sim |  |
| GET | `/v1/commissions/refund-rules/{rule_id}` | `commissions.refundRules.get` | Obter regra global de devolução da taxa |  | `commissions.refund_rules.read` | platform |  |  |
| POST | `/v1/commissions/refund-rules/{rule_id}/retire` | `commissions.refundRules.retire` | Aposentar regra global de devolução da taxa |  | `commissions.refund_rules.manage` | platform | sim |  |
| POST | `/v1/commissions/refund-rules/{rule_id}/revise` | `commissions.refundRules.revise` | Editar regra global de devolução da taxa |  | `commissions.refund_rules.manage` | platform | sim |  |
| GET | `/v1/commissions/refund-rules/{rule_id}/versions` | `commissions.refundRules.versions` | Histórico de revisões de uma regra global |  | `commissions.refund_rules.read` | platform |  |  |
| POST | `/v1/commissions/rule-imports` | `commissions.rules.import` | Import platform commission rules |  | `commissions.rules.manage` | platform | sim |  |
| GET | `/v1/commissions/rules` | `commissions.rules.list` | List platform commission rules |  | `commissions.rules.read` | platform |  | sim |
| POST | `/v1/commissions/rules` | `commissions.rules.create` | Create a platform commission rule |  | `commissions.rules.manage` | platform | sim |  |
| GET | `/v1/commissions/rules/{rule_id}` | `commissions.rules.get` | Get a platform commission rule |  | `commissions.rules.read` | platform |  |  |
| POST | `/v1/commissions/rules/{rule_id}/retire` | `commissions.rules.retire` | Retire a platform commission rule |  | `commissions.rules.manage` | platform | sim |  |
| GET | `/v1/courier-invites/{token}` | `couriers.invites.public` | Read a courier invite by its link | sim |  |  |  |  |
| GET | `/v1/courier-regimes` | `couriers.regimes.list` | List work regimes |  | `couriers.regimes.read` | platform |  |  |
| PUT | `/v1/courier-regimes/{regime_id}` | `couriers.regimes.save` | Save a work regime |  | `couriers.regimes.write` | platform | sim |  |
| GET | `/v1/courier-regimes/{regime_id}/versions` | `couriers.regimeVersions.list` | List the versions of a work regime |  | `couriers.regimes.read` | platform |  |  |
| GET | `/v1/courier-vehicle-types` | `couriers.vehicleTypes.list` | List the vehicle types |  | `couriers.vehicles.read` | platform |  | sim |
| PUT | `/v1/courier-vehicle-types/{code}` | `couriers.vehicleTypes.save` | Create or change a vehicle type |  | `couriers.vehicles.write` | platform | sim |  |
| GET | `/v1/courier/disputes` | `dispatch.myCourierDisputes.list` | List my disputes |  | `dispatch.rides.read` | platform |  |  |
| POST | `/v1/courier/disputes` | `dispatch.myCourierDisputes.open` | Dispute one of my rides |  | `dispatch.rides.write` | platform | sim |  |
| GET | `/v1/courier/disputes/{dispute_id}` | `dispatch.myCourierDisputes.get` | Read one of my disputes |  | `dispatch.rides.read` | platform |  |  |
| POST | `/v1/courier/disputes/{dispute_id}/{action}` | `dispatch.myCourierDisputes.act` | Answer, escalate, withdraw or appeal one of my disputes |  | `dispatch.rides.write` | platform | sim |  |
| POST | `/v1/courier/documents` | `couriers.documents.submit` | Submit a document |  | `couriers.profile.write` | platform | sim |  |
| POST | `/v1/courier/fleet-applications` | `couriers.applications.create` | Apply to a fleet |  | `couriers.profile.write` | platform | sim |  |
| GET | `/v1/courier/fleets` | `couriers.openFleets.list` | List the fleets I can apply to |  | `couriers.profile.read` | platform |  |  |
| PUT | `/v1/courier/location` | `couriers.location.update` | Report my location |  | `couriers.profile.write` | platform |  |  |
| GET | `/v1/courier/me` | `couriers.profile.get` | Get my courier profile |  | `couriers.profile.read` | platform |  |  |
| PUT | `/v1/courier/me` | `couriers.profile.save` | Create or update my courier profile |  | `couriers.profile.write` | platform | sim |  |
| GET | `/v1/courier/offers` | `dispatch.offers.list` | List my open offers |  | `dispatch.rides.read` | platform |  |  |
| POST | `/v1/courier/offers/{offer_id}/accept` | `dispatch.offers.accept` | Accept an offer |  | `dispatch.rides.write` | platform | sim |  |
| POST | `/v1/courier/offers/{offer_id}/refuse` | `dispatch.offers.refuse` | Refuse an offer |  | `dispatch.rides.write` | platform | sim |  |
| GET | `/v1/courier/payouts` | `payouts.courierPayouts.mine` | List what I was paid |  | `payouts.couriers.read` | platform |  | sim |
| PUT | `/v1/courier/presence` | `couriers.presence.update` | Go online or offline |  | `couriers.profile.write` | platform | sim |  |
| GET | `/v1/courier/rating` | `dispatch.courierRating.get` | My rating |  | `dispatch.rides.read` | platform |  | sim |
| GET | `/v1/courier/rides` | `dispatch.rides.list` | List my rides |  | `dispatch.rides.read` | platform |  |  |
| GET | `/v1/courier/route` | `dispatch.route.get` | Get my route |  | `dispatch.rides.read` | platform |  |  |
| POST | `/v1/courier/scans` | `dispatch.scans.create` | Read a volume at pickup |  | `dispatch.rides.write` | platform | sim |  |
| GET | `/v1/courier/tasks/{task_id}` | `dispatch.courierTasks.get` | Get one of my deliveries |  | `dispatch.rides.read` | platform |  |  |
| POST | `/v1/courier/tasks/{task_id}/deliver` | `dispatch.deliveries.confirm` | Confirm a delivery |  | `dispatch.rides.write` | platform | sim |  |
| POST | `/v1/courier/tasks/{task_id}/fail` | `dispatch.deliveries.fail` | Report a failed attempt |  | `dispatch.rides.write` | platform | sim |  |
| POST | `/v1/courier/tasks/{task_id}/proof` | `dispatch.proofs.attach` | Attach proof to a delivery |  | `dispatch.rides.write` | platform | sim |  |
| POST | `/v1/courier/tasks/{task_id}/trail` | `dispatch.deliveries.trail` | Report positions of a ride |  | `dispatch.rides.write` | platform | sim |  |
| GET | `/v1/courier/traffic-signals` | `dispatch.trafficSignals.onTheWay` | Traffic signals of an area, for choosing a route |  | `dispatch.rides.read` | platform |  |  |
| GET | `/v1/courier/traffic-signals/ahead` | `dispatch.trafficSignals.ahead` | Traffic signals ahead |  | `dispatch.rides.read` | platform |  |  |
| POST | `/v1/courier/uploads` | `couriers.uploads.create` | Start sending a file |  | `couriers.profile.write` | platform | sim |  |
| GET | `/v1/courier/uploads/{upload_id}` | `couriers.uploads.get` | Read one of my files |  | `couriers.profile.read` | platform |  |  |
| POST | `/v1/courier/uploads/{upload_id}/complete` | `couriers.uploads.complete` | Confirm a file arrived |  | `couriers.profile.write` | platform | sim |  |
| GET | `/v1/courier/vehicle-types` | `couriers.courierVehicleTypes.list` | List the vehicle types I can pick |  | `couriers.profile.read` | platform |  | sim |
| GET | `/v1/fiscal/attention` | `tax.invoices.attention` | Fila de erros fiscais |  | `tax.invoices.read` | platform |  | sim |
| GET | `/v1/fiscal/certificates/expiring` | `tax.certificates.expiring` | Certificados vencendo |  | `tax.credentials.read` | platform |  | sim |
| POST | `/v1/fiscal/cfop-rule-imports` | `tax.cfopRules.import` | Import platform CFOP rules |  | `tax.cfop_rules.manage` | platform | sim |  |
| GET | `/v1/fiscal/cfop-rules` | `tax.cfopRules.list` | Listar as regras de CFOP da plataforma |  | `tax.fiscal_settings.read` | platform |  | sim |
| PUT | `/v1/fiscal/cfop-rules` | `tax.cfopRules.put` | Gravar uma regra de CFOP da plataforma |  | `tax.cfop_rules.manage` | platform | sim |  |
| GET | `/v1/fiscal/coverage` | `tax.coverage.list` | Listar a cobertura dos provedores |  | `tax.fiscal_settings.read` | platform |  | sim |
| PUT | `/v1/fiscal/coverage` | `tax.coverage.put` | Gravar uma linha da cobertura |  | `tax.fiscal_settings.manage` | platform | sim |  |
| GET | `/v1/fiscal/coverage/{coverage_id}` | `tax.coverage.get` | Ler uma linha da cobertura |  | `tax.fiscal_settings.read` | platform |  |  |
| GET | `/v1/fiscal/settings` | `tax.fiscalSettings.get` | Ler a configuração fiscal global |  | `tax.fiscal_settings.read` | platform |  |  |
| PUT | `/v1/fiscal/settings` | `tax.fiscalSettings.put` | Trocar a configuração fiscal global |  | `tax.fiscal_settings.manage` | platform | sim |  |
| POST | `/v1/fiscal/webhooks/{provider}` | `tax.webhooks.receive` | Receber aviso do provedor fiscal | sim |  |  |  |  |
| GET | `/v1/health/liveness` | `health.liveness.get` | Get liveness | sim |  |  |  |  |
| GET | `/v1/health/readiness` | `health.readiness.get` | Get readiness | sim |  |  |  |  |
| POST | `/v1/licensing/{store_id}/activate` | `storefront.licensing.activate` | Activate a license on a device | sim |  |  |  |  |
| POST | `/v1/licensing/{store_id}/check-update` | `storefront.licensing.checkUpdate` | Is there a newer build for my platform? | sim |  |  |  |  |
| POST | `/v1/licensing/{store_id}/deactivate` | `storefront.licensing.deactivate` | Release a device's seat | sim |  |  |  |  |
| POST | `/v1/licensing/{store_id}/download-latest` | `storefront.licensing.downloadLatest` | Sign a link to the newest build | sim |  |  |  |  |
| GET | `/v1/licensing/{store_id}/public-key` | `storefront.licensing.publicKey` | The store's Ed25519 key that signs licensing answers and offline tokens | sim |  |  |  |  |
| POST | `/v1/licensing/{store_id}/validate` | `storefront.licensing.validate` | Validate a license key | sim |  |  |  |  |
| GET | `/v1/loyalty/metrics` | `loyalty.metrics.get` | Números do programa da plataforma |  | `loyalty.settings.read` | platform |  |  |
| GET | `/v1/loyalty/reconciliation` | `loyalty.reconciliation.get` | Diferenças entre os pontos e o razão |  | `loyalty.settings.read` | platform |  | sim |
| GET | `/v1/loyalty/reconciliation/runs` | `loyalty.reconciliation.runs` | Passagens da conciliação dos pontos |  | `loyalty.settings.read` | platform |  | sim |
| POST | `/v1/loyalty/reconciliation/runs` | `loyalty.reconciliation.run` | Conciliar os pontos agora |  | `loyalty.settings.manage` | platform | sim |  |
| GET | `/v1/loyalty/settings` | `loyalty.settings.get` | Configuração da fidelidade |  | `loyalty.settings.read` | platform |  |  |
| PUT | `/v1/loyalty/settings` | `loyalty.settings.update` | Alterar a configuração da fidelidade |  | `loyalty.settings.manage` | platform | sim |  |
| GET | `/v1/loyalty/store-overrides` | `loyalty.storeOverrides.list` | Lojas com regras próprias |  | `loyalty.overrides.read` | platform |  | sim |
| DELETE | `/v1/loyalty/store-overrides/{store_id}` | `loyalty.storeOverrides.delete` | Remover regras próprias de uma loja |  | `loyalty.overrides.manage` | platform | sim |  |
| GET | `/v1/loyalty/store-overrides/{store_id}` | `loyalty.storeOverrides.get` | Regras próprias de uma loja |  | `loyalty.overrides.read` | platform |  |  |
| PUT | `/v1/loyalty/store-overrides/{store_id}` | `loyalty.storeOverrides.put` | Definir regras próprias de uma loja |  | `loyalty.overrides.manage` | platform | sim |  |
| POST | `/v1/metrics/events` | `reporting.events.collect` | Record what a visitor did | sim |  |  |  |  |
| GET | `/v1/my-balance` | `loyalty.mine.balances` | Meu saldo |  | `loyalty.mine.read` | platform |  |  |
| GET | `/v1/my-balance/stores/{store_id}/carts/{cart_id}` | `loyalty.mine.getBalanceChoice` | Usar o saldo neste carrinho? |  | `loyalty.mine.read` | platform |  |  |
| PUT | `/v1/my-balance/stores/{store_id}/carts/{cart_id}` | `loyalty.mine.setBalanceChoice` | Usar o saldo neste carrinho |  | `loyalty.mine.write` | platform | sim |  |
| POST | `/v1/my-balance/stores/{store_id}/gift-cards` | `loyalty.mine.redeemGiftCard` | Resgatar vale-presente |  | `loyalty.mine.write` | platform | sim |  |
| GET | `/v1/my-downloads` | `digital.mine.list` | My downloads and licenses |  | `digital.mine.read` | platform |  |  |
| POST | `/v1/my-downloads/{grant_id}/releases/{release_id}/link` | `digital.mine.link` | Open a short-lived link to a build I bought |  | `digital.mine.write` | platform | sim |  |
| POST | `/v1/my-licenses/{license_id}/activations/{activation_id}/deactivate` | `digital.mine.deactivate` | Release one of my devices |  | `digital.mine.write` | platform | sim |  |
| GET | `/v1/my-loyalty` | `loyalty.mine.get` | Meus pontos |  | `loyalty.mine.read` | platform |  |  |
| GET | `/v1/my-loyalty/entries` | `loyalty.mine.entries` | Meu extrato de pontos |  | `loyalty.mine.read` | platform |  | sim |
| DELETE | `/v1/my-loyalty/stores/{store_id}/carts/{cart_id}` | `loyalty.mine.clearRedemption` | Não usar pontos num carrinho |  | `loyalty.mine.write` | platform | sim |  |
| GET | `/v1/my-loyalty/stores/{store_id}/carts/{cart_id}` | `loyalty.mine.getRedemption` | Pontos escolhidos para um carrinho |  | `loyalty.mine.read` | platform |  |  |
| PUT | `/v1/my-loyalty/stores/{store_id}/carts/{cart_id}` | `loyalty.mine.setRedemption` | Usar pontos num carrinho |  | `loyalty.mine.write` | platform | sim |  |
| GET | `/v1/my-purchases` | `orders.myPurchases.list` | List my purchases in every store |  | `orders.purchases.read` | platform |  | sim |
| GET | `/v1/my-purchases/{order_id}` | `orders.myPurchases.get` | Read one of my purchases |  | `orders.purchases.read` | platform |  |  |
| GET | `/v1/my-purchases/{order_id}/courier-rating` | `dispatch.myCourierRatings.get` | Read my rating of the courier |  | `dispatch.mine.write` | platform |  |  |
| POST | `/v1/my-purchases/{order_id}/courier-rating` | `dispatch.myCourierRatings.submit` | Rate the courier of my delivery |  | `dispatch.mine.write` | platform | sim |  |
| GET | `/v1/my-purchases/{order_id}/delivery-proof` | `orders.myPurchases.deliveryProof` | See the proof of my delivery |  | `orders.purchases.read` | platform |  |  |
| GET | `/v1/my-purchases/{order_id}/invoices` | `tax.myInvoices.list` | Notas da minha compra |  | `tax.purchase_invoices.read` | platform |  |  |
| GET | `/v1/my-purchases/{order_id}/invoices/{document_id}/files/{kind}` | `tax.myInvoices.download` | Baixar o XML ou o DANFE da minha compra |  | `tax.purchase_invoices.read` | platform |  |  |
| GET | `/v1/my-purchases/{order_id}/messages` | `orders.myMessages.list` | Read the conversation of my purchase |  | `orders.purchases.read` | platform |  |  |
| POST | `/v1/my-purchases/{order_id}/messages` | `orders.myMessages.post` | Write to the store about my purchase |  | `orders.conversation.write` | platform | sim |  |
| GET | `/v1/my-purchases/{order_id}/messages/unread` | `orders.myMessages.unread` | Count the store's messages I have not read |  | `orders.purchases.read` | platform |  |  |
| GET | `/v1/my-purchases/{order_id}/tracking` | `orders.myPurchases.tracking` | Follow my delivery on the map |  | `orders.purchases.read` | platform |  |  |
| GET | `/v1/my-subscriptions` | `subscriptions.mine.list` | List my subscriptions |  | `subscriptions.mine.read` | platform |  | sim |
| POST | `/v1/my-subscriptions/{subscription_id}/cancel` | `subscriptions.mine.cancel` | Cancel my subscription |  | `subscriptions.mine.write` | platform | sim |  |
| GET | `/v1/my-subscriptions/{subscription_id}/pix` | `subscriptions.mine.pix` | Read the consent QR code of my pending subscription |  | `subscriptions.mine.read` | platform |  |  |
| POST | `/v1/organizations/{organization_id}/courier-documents/{document_id}/review` | `couriers.documents.review` | Approve or reject a courier's document |  | `couriers.couriers.review` | organization | sim |  |
| GET | `/v1/organizations/{organization_id}/courier-fleets` | `couriers.networkFleets.list` | List the fleets of the network |  | `couriers.fleets.read` | organization |  |  |
| POST | `/v1/organizations/{organization_id}/courier-fleets` | `couriers.networkFleets.create` | Create a fleet of the network |  | `couriers.fleets.write` | organization | sim |  |
| GET | `/v1/organizations/{organization_id}/courier-fleets/{fleet_id}/members` | `couriers.networkMembers.list` | List the couriers of a fleet of the network |  | `couriers.fleets.read` | organization |  |  |
| DELETE | `/v1/organizations/{organization_id}/courier-fleets/{fleet_id}/members/{courier_id}` | `couriers.networkMembers.remove` | Remove a courier from a fleet of the network |  | `couriers.fleets.write` | organization | sim |  |
| PUT | `/v1/organizations/{organization_id}/courier-fleets/{fleet_id}/members/{courier_id}` | `couriers.networkMembers.put` | Put a courier in a fleet of the network |  | `couriers.fleets.write` | organization | sim |  |
| GET | `/v1/organizations/{organization_id}/courier-payouts` | `payouts.courierPayouts.list` | List the network's payments to couriers |  | `payouts.couriers.read` | organization |  | sim |
| POST | `/v1/organizations/{organization_id}/courier-payouts` | `payouts.courierPayouts.record` | Record a payment to a courier |  | `payouts.couriers.write` | organization | sim |  |
| GET | `/v1/organizations/{organization_id}/courier-ratings` | `dispatch.networkCourierRatings.list` | Courier ratings of the network |  | `dispatch.reports.read` | organization |  | sim |
| GET | `/v1/organizations/{organization_id}/courier-ratings/ranking` | `dispatch.networkCourierRatings.ranking` | Courier rating ranking of the network |  | `dispatch.reports.read` | organization |  | sim |
| GET | `/v1/organizations/{organization_id}/courier-regimes` | `couriers.networkRegimes.list` | List the work regimes a network may assign |  | `couriers.regimes.read` | organization |  |  |
| GET | `/v1/organizations/{organization_id}/courier-regimes/{regime_id}/versions` | `couriers.networkRegimeVersions.list` | List the versions of a work regime |  | `couriers.regimes.read` | organization |  |  |
| GET | `/v1/organizations/{organization_id}/courier-vehicle-types` | `couriers.networkVehicleTypes.list` | List the vehicle types |  | `couriers.couriers.read` | organization |  | sim |
| GET | `/v1/organizations/{organization_id}/couriers` | `couriers.networkCouriers.list` | List the couriers of the network |  | `couriers.couriers.read` | organization |  |  |
| GET | `/v1/organizations/{organization_id}/couriers/{courier_id}` | `couriers.networkCouriers.get` | Get a courier of the network |  | `couriers.couriers.read` | organization |  |  |
| GET | `/v1/organizations/{organization_id}/couriers/{courier_id}/payouts/owed` | `payouts.courierPayouts.owed` | Read what the network owes a courier |  | `payouts.couriers.read` | organization |  |  |
| POST | `/v1/organizations/{organization_id}/couriers/{courier_id}/review` | `couriers.networkCouriers.review` | Approve, reject or suspend a courier |  | `couriers.couriers.review` | organization | sim |  |
| GET | `/v1/organizations/{organization_id}/couriers/{courier_id}/uploads/{upload_id}` | `couriers.uploads.review` | Read a file of a courier of the network |  | `couriers.couriers.read` | organization |  |  |
| GET | `/v1/organizations/{organization_id}/delivery-reports/rides` | `dispatch.reports.rides` | Report the network's rides |  | `dispatch.reports.read` | organization |  | sim |
| GET | `/v1/organizations/{organization_id}/delivery-reports/tasks` | `dispatch.reports.tasks` | Report the network's deliveries |  | `dispatch.reports.read` | organization |  | sim |
| GET | `/v1/organizations/{organization_id}/delivery-tasks/{task_id}` | `dispatch.networkTasks.get` | Get a delivery of the network |  | `dispatch.reports.read` | organization |  |  |
| GET | `/v1/organizations/{organization_id}/delivery-tasks/{task_id}/tracking` | `dispatch.networkTasks.tracking` | Follow a delivery of the network on the map |  | `dispatch.reports.read` | organization |  |  |
| POST | `/v1/organizations/{organization_id}/dispatch/period-closings` | `dispatch.periodClosings.create` | Close a courier's period by hand |  | `dispatch.periods.write` | organization | sim |  |
| GET | `/v1/organizations/{organization_id}/ledger/accounts` | `ledger.accounts.list` | List ledger accounts |  | `ledger.accounts.read` | organization |  | sim |
| POST | `/v1/organizations/{organization_id}/ledger/accounts` | `ledger.accounts.open` | Open an account of the chart |  | `ledger.accounts.write` | organization | sim |  |
| GET | `/v1/organizations/{organization_id}/ledger/accounts/{account_id}` | `ledger.accounts.get` | Get a ledger account |  | `ledger.accounts.read` | organization |  |  |
| GET | `/v1/organizations/{organization_id}/ledger/accounts/{account_id}/balance-check` | `ledger.balances.check` | Check a balance against its entries |  | `ledger.balances.read` | organization |  |  |
| POST | `/v1/organizations/{organization_id}/ledger/accounts/{account_id}/balance-rebuild` | `ledger.balances.rebuild` | Rebuild a balance from the entries |  | `ledger.balances.rebuild` | organization | sim |  |
| POST | `/v1/organizations/{organization_id}/ledger/adjustments` | `ledger.adjustments.post` | Post a manual adjustment |  | `ledger.adjustments.post` | organization | sim |  |
| GET | `/v1/organizations/{organization_id}/ledger/balances` | `ledger.balances.list` | List balances |  | `ledger.balances.read` | organization |  | sim |
| GET | `/v1/organizations/{organization_id}/ledger/transaction-exports` | `ledger.transactions.export` | Export the journal |  | `ledger.transactions.read` | organization |  |  |
| GET | `/v1/organizations/{organization_id}/ledger/transactions` | `ledger.transactions.list` | List journal transactions |  | `ledger.transactions.read` | organization |  | sim |
| GET | `/v1/organizations/{organization_id}/ledger/transactions/{transaction_id}` | `ledger.transactions.get` | Get a journal transaction |  | `ledger.transactions.read` | organization |  |  |
| GET | `/v1/organizations/{organization_id}/reconciliation/cases` | `reconciliation.cases.list` | List reconciliation cases |  | `reconciliation.cases.read` | organization |  | sim |
| GET | `/v1/organizations/{organization_id}/reconciliation/cases/{case_id}` | `reconciliation.cases.get` | Get a reconciliation case |  | `reconciliation.cases.read` | organization |  |  |
| POST | `/v1/organizations/{organization_id}/reconciliation/cases/{case_id}/dismiss` | `reconciliation.cases.dismiss` | Dismiss a reconciliation case |  | `reconciliation.cases.write` | organization | sim |  |
| GET | `/v1/organizations/{organization_id}/traffic-signals` | `dispatch.networkTrafficSignals.list` | Traffic signals as the network's rides saw them |  | `dispatch.reports.read` | organization |  |  |
| GET | `/v1/partner-portal/dashboard` | `partners.portal.dashboard` | The executive view: KPIs, revenue, costs, growth, projections, cap table |  | `partners.portal.read` | platform |  |  |
| GET | `/v1/partner-portal/definitions` | `partners.portal.definitions` | What each metric of the panel means |  | `partners.portal.read` | platform |  |  |
| GET | `/v1/partner-portal/me` | `partners.portal.me` | Who I am in the partners' area |  | `partners.portal.read` | platform |  |  |
| GET | `/v1/partner-portal/metrics/concentration` | `partners.portal.concentration` | Concentration: how much of the sales few groups hold |  | `partners.portal.read` | platform |  |  |
| GET | `/v1/partner-portal/metrics/unit-economics` | `partners.portal.unitEconomics` | Unit economics: the contribution margin per order |  | `partners.portal.read` | platform |  |  |
| GET | `/v1/partner-portal/reports` | `partners.portal.reports` | The history of generated investor reports |  | `partners.portal.read` | platform |  |  |
| GET | `/v1/partner-portal/reports/download` | `partners.portal.download` | Download the investor report (PDF, CSV or XLSX) |  | `partners.portal.read` | platform |  |  |
| GET | `/v1/partner-portal/sales` | `partners.portal.sales` | The platform's sales performance |  | `partners.portal.read` | platform |  | sim |
| GET | `/v1/partner-portal/sales/export` | `partners.sales.export` | Export the platform's sales performance (CSV) |  | `partners.portal.read` | platform |  |  |
| GET | `/v1/partner-portal/share` | `partners.portal.share` | My share of the platform fee |  | `partners.portal.read` | platform |  |  |
| GET | `/v1/partner-portal/updates` | `partners.portal.updates` | The investors' wall: milestones and updates from the develop |  | `partners.portal.read` | platform |  |  |
| POST | `/v1/partner-portal/withdrawals` | `partners.portal.withdraw` | Ask for a withdrawal of my available balance |  | `partners.withdrawals.create` | platform | sim |  |
| PUT | `/v1/payment-options` | `payments.platformOptions.set` | Set the platform payment options |  | `payments.credentials.manage` | platform | sim |  |
| GET | `/v1/payment-providers` | `payments.platformProviders.list` | List payment providers |  | `payments.credentials.read` | platform |  |  |
| DELETE | `/v1/payment-providers/{provider}/credential` | `payments.platformCredentials.retire` | Retire the platform credential |  | `payments.credentials.manage` | platform | sim |  |
| PUT | `/v1/payment-providers/{provider}/credential` | `payments.platformCredentials.set` | Set the platform credential |  | `payments.credentials.manage` | platform | sim |  |
| PUT | `/v1/payment-providers/{provider}/credential/environment` | `payments.platformCredentials.switchEnvironment` | Switch the platform credential environment |  | `payments.credentials.manage` | platform | sim |  |
| POST | `/v1/payment-providers/{provider}/credential/reveal` | `payments.platformCredentials.reveal` | Show the platform webhook secret again |  | `payments.credentials.reveal` | platform |  |  |
| POST | `/v1/payment-providers/{provider}/credential/test` | `payments.platformCredentials.test` | Test the platform credential |  | `payments.credentials.manage` | platform | sim |  |
| POST | `/v1/payment-providers/{provider}/credential/test-draft` | `payments.platformCredentials.testDraft` | Test a platform credential before saving it |  | `payments.credentials.manage` | platform | sim |  |
| PUT | `/v1/payment-providers/{provider}/settings` | `payments.platformProviders.configure` | Switch a payment provider on or off |  | `payments.credentials.manage` | platform | sim |  |
| POST | `/v1/payment-webhooks/{provider}/{credential_id}` | `payments.webhooks.receive` | Receive provider webhook | sim |  |  |  |  |
| GET | `/v1/platform/chat-channels` | `orders.platformChat.get` | The platform's chat channels |  | `orders.chat.read` | platform |  |  |
| PUT | `/v1/platform/chat-channels/{provider}` | `orders.platformChat.set` | Change one of the platform's chat channels |  | `orders.chat.write` | platform | sim |  |
| GET | `/v1/platform/courier-disputes` | `dispatch.platformCourierDisputes.list` | The mediation queue of courier disputes |  | `dispatch.disputes.read` | platform |  |  |
| GET | `/v1/platform/courier-fleets` | `couriers.platformFleets.list` | List the fleets of every network |  | `couriers.fleets.read` | platform |  | sim |
| GET | `/v1/platform/courier-payouts` | `payouts.platformCourierPayouts.list` | List every network's payments to couriers |  | `payouts.couriers.read` | platform |  | sim |
| GET | `/v1/platform/courier-ratings` | `dispatch.courierRatings.list` | Courier ratings |  | `dispatch.tasks.read` | platform |  | sim |
| GET | `/v1/platform/courier-ratings/ranking` | `dispatch.courierRatings.ranking` | Courier rating ranking |  | `dispatch.tasks.read` | platform |  | sim |
| GET | `/v1/platform/couriers` | `couriers.platformCouriers.list` | List the couriers of every network |  | `couriers.couriers.read` | platform |  | sim |
| GET | `/v1/platform/delivery-reports/rides` | `dispatch.platformReports.rides` | Report every network's rides |  | `dispatch.reports.read` | platform |  | sim |
| GET | `/v1/platform/delivery-reports/tasks` | `dispatch.platformReports.tasks` | Report every network's deliveries |  | `dispatch.reports.read` | platform |  | sim |
| GET | `/v1/platform/digital/metrics` | `digital.platform.metrics` | Digital goods totals of every store |  | `digital.platform.read` | platform |  |  |
| GET | `/v1/platform/disputes` | `returns.platformDisputes.list` | List the disputes of every store |  | `returns.disputes.read` | platform |  | sim |
| GET | `/v1/platform/disputes/alerts` | `returns.platformDisputes.alerts` | Mediation alert |  | `returns.disputes.read` | platform |  |  |
| GET | `/v1/platform/escrows` | `payouts.platformEscrows.list` | List the escrows of every store |  | `payouts.escrows.read` | platform |  | sim |
| GET | `/v1/platform/ledger/transactions` | `ledger.platformTransactions.list` | List the ledger transactions of every store |  | `ledger.transactions.read` | platform |  | sim |
| GET | `/v1/platform/loyalty/entries` | `loyalty.platformWallet.entries` | Extrato de pontos de um comprador |  | `loyalty.wallets.read` | platform |  | sim |
| GET | `/v1/platform/loyalty/wallet` | `loyalty.platformWallet.get` | Pontos de um comprador |  | `loyalty.wallets.read` | platform |  |  |
| GET | `/v1/platform/manual-payments` | `payments.platformManualPayments.list` | List the manual payments to confirm of every store |  | `payments.payments.read` | platform |  | sim |
| GET | `/v1/platform/metrics/breakdown` | `reporting.metrics.breakdown` | Traffic by one dimension |  | `reporting.metrics.read` | platform |  | sim |
| GET | `/v1/platform/metrics/events` | `reporting.metrics.events` | Raw events |  | `reporting.metrics.read` | platform |  | sim |
| GET | `/v1/platform/metrics/live` | `reporting.metrics.live` | Who is here now |  | `reporting.metrics.read` | platform |  |  |
| GET | `/v1/platform/metrics/overview` | `reporting.metrics.overview` | Marketplace KPIs |  | `reporting.metrics.read` | platform |  |  |
| GET | `/v1/platform/metrics/places` | `reporting.metrics.places` | Where visitors are |  | `reporting.metrics.read` | platform |  |  |
| GET | `/v1/platform/metrics/sellers` | `reporting.metrics.sellers` | Sellers' performance |  | `reporting.metrics.read` | platform |  | sim |
| GET | `/v1/platform/metrics/try-on` | `reporting.metrics.tryOn` | Try-on conversion |  | `reporting.metrics.read` | platform |  | sim |
| GET | `/v1/platform/order-messages` | `orders.platformMessages.list` | List order messages for moderation |  | `orders.messages.moderate` | platform |  | sim |
| GET | `/v1/platform/orders` | `orders.platformOrders.list` | List the orders of every store |  | `orders.orders.read` | platform |  | sim |
| GET | `/v1/platform/partner-entries` | `partners.entries.list` | List the figures the develop informed (costs, revenue, cash, valuation, targets) |  | `partners.finance.read` | platform |  |  |
| PUT | `/v1/platform/partner-entries` | `partners.entries.save` | Inform a figure of a month; the same kind, category and month replaces it |  | `partners.finance.write` | platform | sim |  |
| DELETE | `/v1/platform/partner-entries/{entry_id}` | `partners.entries.delete` | Remove an informed figure |  | `partners.finance.write` | platform | sim |  |
| PUT | `/v1/platform/partner-metric-definitions/{key}` | `partners.definitions.set` | Write what a metric is called and means |  | `partners.partners.write` | platform | sim |  |
| GET | `/v1/platform/partner-report-schedules` | `partners.schedules.list` | List the scheduled investor reports |  | `partners.partners.read` | platform |  |  |
| PUT | `/v1/platform/partner-report-schedules` | `partners.schedules.set` | Schedule (or stop) a report e-mailed to the partners |  | `partners.reports.write` | platform | sim |  |
| GET | `/v1/platform/partner-scenarios` | `partners.scenarios.list` | List the projection scenarios |  | `partners.finance.read` | platform |  |  |
| PUT | `/v1/platform/partner-scenarios` | `partners.scenarios.replace` | Replace the projection scenarios |  | `partners.finance.write` | platform | sim |  |
| GET | `/v1/platform/partner-shares/audit-report` | `partners.shares.audit` | Audit report of the partners' share (PDF, XLSX or CSV) |  | `partners.shares.read` | platform |  |  |
| GET | `/v1/platform/partner-shares/balances` | `partners.shares.balances` | Partners' balances at a moment |  | `partners.shares.read` | platform |  |  |
| POST | `/v1/platform/partner-shares/close` | `partners.shares.close` | Run the closing now |  | `partners.shares.manage` | platform | sim |  |
| GET | `/v1/platform/partner-shares/entries` | `partners.shares.entries` | The partners' ledger (statement) |  | `partners.shares.read` | platform |  |  |
| GET | `/v1/platform/partner-shares/policies` | `partners.shares.policies` | Share policies in force, now and before |  | `partners.shares.read` | platform |  |  |
| GET | `/v1/platform/partner-shares/verify` | `partners.shares.verify` | Check the partners' ledger for divergences |  | `partners.shares.read` | platform |  |  |
| POST | `/v1/platform/partner-updates` | `partners.updates.post` | Post on the investors' wall |  | `partners.updates.write` | platform | sim |  |
| DELETE | `/v1/platform/partner-updates/{update_id}` | `partners.updates.delete` | Remove a post from the wall |  | `partners.updates.write` | platform | sim |  |
| GET | `/v1/platform/partner-withdrawals` | `partners.withdrawals.list` | The partners' withdrawals |  | `partners.withdrawals.read` | platform |  |  |
| POST | `/v1/platform/partner-withdrawals/{withdrawal_id}/approve` | `partners.withdrawals.approve` | Approve a withdrawal |  | `partners.withdrawals.decide` | platform | sim |  |
| POST | `/v1/platform/partner-withdrawals/{withdrawal_id}/failed` | `partners.withdrawals.failed` | Record a withdrawal that failed: the amount returns to available |  | `partners.withdrawals.decide` | platform | sim |  |
| POST | `/v1/platform/partner-withdrawals/{withdrawal_id}/paid` | `partners.withdrawals.paid` | Record a withdrawal paid, with the transfer id and receipt |  | `partners.withdrawals.decide` | platform | sim |  |
| POST | `/v1/platform/partner-withdrawals/{withdrawal_id}/pay` | `partners.withdrawals.pay` | Pay an approved withdrawal through Asaas |  | `partners.withdrawals.decide` | platform | sim |  |
| POST | `/v1/platform/partner-withdrawals/{withdrawal_id}/reject` | `partners.withdrawals.reject` | Reject a withdrawal: the amount returns to available |  | `partners.withdrawals.decide` | platform | sim |  |
| GET | `/v1/platform/partners` | `partners.partners.list` | List the partners, investors and advisors |  | `partners.partners.read` | platform |  |  |
| POST | `/v1/platform/partners` | `partners.partners.create` | Register and invite a partner |  | `partners.partners.write` | platform | sim |  |
| DELETE | `/v1/platform/partners/{partner_id}` | `partners.partners.delete` | Remove a partner and revoke the partner role |  | `partners.partners.write` | platform | sim |  |
| GET | `/v1/platform/partners/{partner_id}` | `partners.partners.get` | Read a partner |  | `partners.partners.read` | platform |  |  |
| PUT | `/v1/platform/partners/{partner_id}` | `partners.partners.update` | Change a partner's terms and sections |  | `partners.partners.write` | platform | sim |  |
| GET | `/v1/platform/partners/{partner_id}/members` | `partners.members.list` | List the people of a company partner |  | `partners.partners.read` | platform |  |  |
| POST | `/v1/platform/partners/{partner_id}/members` | `partners.members.create` | Add a person to a company partner |  | `partners.partners.write` | platform | sim |  |
| DELETE | `/v1/platform/partners/{partner_id}/members/{member_id}` | `partners.members.delete` | Remove a member and revoke their access |  | `partners.partners.write` | platform | sim |  |
| GET | `/v1/platform/partners/{partner_id}/members/{member_id}` | `partners.members.get` | Read a member of a company partner |  | `partners.partners.read` | platform |  |  |
| PUT | `/v1/platform/partners/{partner_id}/members/{member_id}` | `partners.members.update` | Change a member of a company partner |  | `partners.partners.write` | platform | sim |  |
| POST | `/v1/platform/partners/{partner_id}/reactivate` | `partners.partners.reactivate` | Reactivate a suspended partner |  | `partners.partners.write` | platform | sim |  |
| POST | `/v1/platform/partners/{partner_id}/suspend` | `partners.partners.suspend` | Suspend a partner: the login is blocked |  | `partners.partners.write` | platform | sim |  |
| POST | `/v1/platform/payments/{payment_id}/sandbox/{action}` | `payments.sandbox.use` | Simulate an action on a payment at the provider's sandbox |  | `payments.sandbox.use` | platform | sim |  |
| GET | `/v1/platform/reports/commissions` | `reporting.platformCommissions.list` | Daily commissions of every store |  | `reporting.reports.read` | platform |  |  |
| GET | `/v1/platform/reports/sales` | `reporting.platformSales.list` | Daily sales of every store |  | `reporting.reports.read` | platform |  |  |
| GET | `/v1/platform/reports/shipments` | `reporting.platformShipments.list` | Daily shipments of every store |  | `reporting.reports.read` | platform |  |  |
| GET | `/v1/platform/returns` | `returns.platformRequests.list` | List the return requests of every store |  | `returns.requests.read` | platform |  | sim |
| GET | `/v1/platform/risk/parties` | `risk.partyRecords.list` | Dispute record and abuse signals of buyers and couriers |  | `risk.parties.read` | platform |  |  |
| GET | `/v1/platform/settlements` | `payouts.platformSettlements.list` | List the settlements of every store |  | `payouts.settlements.read` | platform |  | sim |
| GET | `/v1/platform/settlements/holds` | `payouts.platformDisputeHolds.list` | List the repasses held by disputes of every store |  | `payouts.settlements.read` | platform |  | sim |
| GET | `/v1/platform/shipments` | `shipping.platformShipments.list` | List the shipments of every store |  | `shipping.shipments.read` | platform |  | sim |
| GET | `/v1/platform/traffic-signals` | `dispatch.trafficSignals.list` | Traffic signals and their estimated wait |  | `dispatch.reports.read` | platform |  |  |
| POST | `/v1/platform/traffic-signals/import` | `dispatch.trafficSignals.import` | Import the map's traffic signals of an area |  | `dispatch.tasks.write` | platform | sim |  |
| GET | `/v1/public/loyalty` | `loyalty.publicPrograms.get` | Programas de fidelidade em vigor | sim |  |  |  |  |
| GET | `/v1/public/stores/{store_id}/gift-cards` | `loyalty.publicGiftCards.get` | A loja aceita vale-presente? | sim |  |  |  |  |
| POST | `/v1/shipping-notifications/{carrier}` | `shipping.notifications.receive` | Receive a carrier notification | sim |  |  |  |  |
| GET | `/v1/storefronts/stores/{store_id}/boleto-installments` | `storefront.boletoInstallments.get` | Se a loja parcela no boleto (crediário) | sim |  |  |  |  |
| GET | `/v1/storefronts/stores/{store_id}/pay-on-delivery` | `storefront.payOnDelivery.get` | Se a loja aceita pagar na entrega | sim |  |  |  |  |
| POST | `/v1/storefronts/{store_id}/checkouts` | `storefront.checkouts.create` | Buy what is in a cart | sim |  |  |  |  |
| GET | `/v1/storefronts/{store_id}/checkouts/{checkout_id}` | `storefront.checkouts.get` | Read a checkout | sim |  |  |  |  |
| GET | `/v1/storefronts/{store_id}/digital-products` | `storefront.digital.list` | Which of these products are digital, with their builds | sim |  |  |  |  |
| GET | `/v1/storefronts/{store_id}/dispute-rules` | `storefront.disputeRules.get` | Dispute rules of a shop | sim |  |  |  |  |
| POST | `/v1/storefronts/{store_id}/payments/card-tokens` | `payments.cards.use` | Tokenize my card at the store's provider |  | `carts.mine.use` | store |  |  |
| GET | `/v1/storefronts/{store_id}/products/{product_id}/subscription-plans` | `storefront.subscriptionPlans.list` | Subscription plans of a product | sim |  |  |  |  |
| GET | `/v1/storefronts/{store_id}/same-day` | `storefront.sameDay.get` | Whether the shop's products arrive today | sim |  |  |  |  |
| POST | `/v1/storefronts/{store_id}/shipping-quotes` | `storefront.shippingQuotes.create` | Quote shipping for a cart | sim |  |  |  |  |
| POST | `/v1/storefronts/{store_id}/subscriptions` | `subscriptions.mine.start` | Subscribe to a plan |  | `subscriptions.mine.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/anticipations` | `payments.anticipations.list` | Antecipações da loja |  | `payments.anticipations.read` | store |  |  |
| GET | `/v1/stores/{store_id}/chargebacks` | `risk.chargebacks.list` | List chargebacks |  | `risk.chargebacks.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/chargebacks/{chargeback_id}` | `risk.chargebacks.get` | Get chargeback |  | `risk.chargebacks.read` | store |  |  |
| POST | `/v1/stores/{store_id}/chargebacks/{chargeback_id}/accept` | `risk.chargebacks.accept` | Accept chargeback |  | `risk.chargebacks.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/chargebacks/{chargeback_id}/classify` | `risk.chargebacks.classify` | Classify a chargeback |  | `risk.chargebacks.classify` | store | sim |  |
| POST | `/v1/stores/{store_id}/chargebacks/{chargeback_id}/contest` | `risk.chargebacks.contest` | Contest chargeback |  | `risk.chargebacks.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/chargebacks/{chargeback_id}/resolve` | `risk.chargebacks.resolve` | Record the issuer's ruling |  | `risk.chargebacks.resolve` | store | sim |  |
| GET | `/v1/stores/{store_id}/chat-channels` | `orders.chatChannels.get` | The store's chat channels |  | `orders.chat.read` | store |  |  |
| PUT | `/v1/stores/{store_id}/chat-channels/{provider}` | `orders.chatChannels.set` | Change one of the store's chat channels |  | `orders.chat.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/chat-relays` | `orders.chatRelays.list` | History of the store's chat relays |  | `orders.chat.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/checkouts` | `checkout.checkouts.create` | Check out a cart |  | `checkout.checkouts.create` | store | sim |  |
| GET | `/v1/stores/{store_id}/checkouts/{checkout_id}` | `checkout.checkouts.get` | Get checkout |  | `checkout.checkouts.read` | store |  |  |
| POST | `/v1/stores/{store_id}/checkouts/{checkout_id}/resume` | `checkout.checkouts.resume` | Resume checkout |  | `checkout.checkouts.create` | store | sim |  |
| GET | `/v1/stores/{store_id}/commissions/quote` | `commissions.quotes.get` | Explain the commission of a hypothetical sale |  | `commissions.rules.read` | store |  |  |
| GET | `/v1/stores/{store_id}/commissions/refund-decisions/{decision_id}` | `commissions.refundDecisions.get` | Obter decisão de devolução congelada |  | `commissions.refund_decisions.read` | store |  |  |
| POST | `/v1/stores/{store_id}/commissions/refund-decisions/{decision_id}/reprocess` | `commissions.refundDecisions.reprocess` | Reprocessar uma decisão de devolução com a tabela atual |  | `commissions.refund_decisions.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/commissions/refund-policy` | `commissions.refundPolicy.get` | Política de devolução da taxa que se aplica à loja |  | `commissions.refund_rules.read` | store |  |  |
| POST | `/v1/stores/{store_id}/commissions/refund-policy/simulate` | `commissions.refundPolicy.simulate` | Simular a decisão de uma devolução |  | `commissions.refund_rules.read` | store |  |  |
| GET | `/v1/stores/{store_id}/commissions/refund-rules` | `commissions.storeRefundRules.list` | Listar regras de devolução da taxa da loja |  | `commissions.refund_rules.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/commissions/refund-rules` | `commissions.storeRefundRules.create` | Criar regra de devolução da taxa da loja |  | `commissions.refund_rules.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/commissions/refund-rules/import` | `commissions.storeRefundRules.import` | Importar regras de devolução da taxa da loja |  | `commissions.refund_rules.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/commissions/refund-rules/{rule_id}` | `commissions.storeRefundRules.get` | Obter regra de devolução da taxa da loja |  | `commissions.refund_rules.read` | store |  |  |
| POST | `/v1/stores/{store_id}/commissions/refund-rules/{rule_id}/retire` | `commissions.storeRefundRules.retire` | Aposentar regra de devolução da taxa da loja |  | `commissions.refund_rules.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/commissions/refund-rules/{rule_id}/revise` | `commissions.storeRefundRules.revise` | Editar regra de devolução da taxa da loja |  | `commissions.refund_rules.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/commissions/refund-rules/{rule_id}/versions` | `commissions.storeRefundRules.versions` | Histórico de revisões de uma regra da loja |  | `commissions.refund_rules.read` | store |  |  |
| POST | `/v1/stores/{store_id}/commissions/rule-imports` | `commissions.storeRules.import` | Import a store's commission rules |  | `commissions.rules.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/commissions/rules` | `commissions.storeRules.list` | List the store's commission rules |  | `commissions.rules.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/commissions/rules` | `commissions.storeRules.create` | Create a commission rule for a store |  | `commissions.rules.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/commissions/rules/{rule_id}/retire` | `commissions.storeRules.retire` | Retire a store commission rule |  | `commissions.rules.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/courier-disputes` | `dispatch.courierDisputes.list` | List the store's courier disputes |  | `dispatch.disputes.read` | store |  |  |
| POST | `/v1/stores/{store_id}/courier-disputes` | `dispatch.courierDisputes.open` | Dispute the courier of a ride |  | `dispatch.disputes.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/courier-disputes/{dispute_id}` | `dispatch.courierDisputes.get` | Read a courier dispute |  | `dispatch.disputes.read` | store |  |  |
| POST | `/v1/stores/{store_id}/courier-disputes/{dispute_id}/decide` | `dispatch.courierDisputes.decide` | Decide a courier dispute |  | `dispatch.disputes.decide` | store | sim |  |
| POST | `/v1/stores/{store_id}/courier-disputes/{dispute_id}/{action}` | `dispatch.courierDisputes.act` | Answer, escalate, withdraw or appeal a courier dispute |  | `dispatch.disputes.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/courier-fleets` | `couriers.storeFleets.list` | List the fleets of the store |  | `couriers.fleets.read` | store |  |  |
| POST | `/v1/stores/{store_id}/courier-fleets` | `couriers.storeFleets.create` | Create a fleet of the store |  | `couriers.fleets.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/courier-fleets/{fleet_id}/members` | `couriers.storeMembers.list` | List the couriers of a fleet of the store |  | `couriers.fleets.read` | store |  |  |
| DELETE | `/v1/stores/{store_id}/courier-fleets/{fleet_id}/members/{courier_id}` | `couriers.storeMembers.remove` | Remove a courier from a fleet of the store |  | `couriers.fleets.write` | store | sim |  |
| PUT | `/v1/stores/{store_id}/courier-fleets/{fleet_id}/members/{courier_id}` | `couriers.storeMembers.put` | Put a courier in a fleet of the store |  | `couriers.fleets.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/courier-invite-imports` | `couriers.storeInvites.import` | Import courier invites |  | `couriers.invites.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/courier-invites` | `couriers.storeInvites.list` | List the store's courier invites |  | `couriers.invites.read` | store |  |  |
| POST | `/v1/stores/{store_id}/courier-invites` | `couriers.storeInvites.create` | Invite a courier of the store |  | `couriers.invites.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/courier-invites/{invite_id}/cancel` | `couriers.storeInvites.cancel` | Cancel a courier invite |  | `couriers.invites.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/courier-invites/{invite_id}/resend` | `couriers.storeInvites.resend` | Send a courier invite again |  | `couriers.invites.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/courier-vehicle-types` | `couriers.storeVehicleTypes.list` | List the vehicle types |  | `couriers.fleets.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/delivery-labels` | `dispatch.labels.print` | Print labels |  | `dispatch.labels.read` | store |  |  |
| POST | `/v1/stores/{store_id}/delivery-scans` | `dispatch.receipts.create` | Read a returning volume in |  | `dispatch.tasks.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/delivery-tasks` | `dispatch.tasks.list` | List local deliveries |  | `dispatch.tasks.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/delivery-tasks/{task_id}` | `dispatch.tasks.get` | Get a local delivery |  | `dispatch.tasks.read` | store |  |  |
| POST | `/v1/stores/{store_id}/delivery-tasks/{task_id}/details` | `dispatch.tasks.details` | Set distance and window of a delivery |  | `dispatch.tasks.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/delivery-tasks/{task_id}/proof` | `dispatch.tasks.proof` | See the proof of a delivery |  | `dispatch.tasks.read` | store |  |  |
| POST | `/v1/stores/{store_id}/delivery-tasks/{task_id}/retry` | `dispatch.tasks.retry` | Try the delivery again |  | `dispatch.tasks.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/delivery-tasks/{task_id}/return` | `dispatch.tasks.return` | Bring the volumes back |  | `dispatch.tasks.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/delivery-tasks/{task_id}/tracking` | `dispatch.tasks.tracking` | Follow a local delivery on the map |  | `dispatch.tasks.read` | store |  |  |
| GET | `/v1/stores/{store_id}/delivery-volumes/{volume_id}/custody` | `dispatch.custody.get` | Get the chain of custody of a volume |  | `dispatch.custody.read` | store |  |  |
| GET | `/v1/stores/{store_id}/digital/activations` | `digital.activations.list` | The store's latest license activations |  | `digital.licenses.read` | store |  |  |
| GET | `/v1/stores/{store_id}/digital/api-keys` | `digital.apiKeys.list` | The store's licensing API keys |  | `digital.licenses.read` | store |  |  |
| POST | `/v1/stores/{store_id}/digital/api-keys` | `digital.apiKeys.create` | Create a licensing API key (secret shown once) |  | `digital.licenses.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/digital/api-keys/{key_id}/revoke` | `digital.apiKeys.revoke` | Revoke a licensing API key |  | `digital.licenses.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/digital/downloads` | `digital.downloads.list` | The store's download log |  | `digital.grants.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/digital/grants` | `digital.grants.list` | List who has access to the store's digital products |  | `digital.grants.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/digital/grants` | `digital.grants.create` | Give a buyer access without an order |  | `digital.grants.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/digital/grants/{grant_id}/extend` | `digital.grants.extend` | Extend a buyer's access or reset its download count |  | `digital.grants.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/digital/grants/{grant_id}/license` | `digital.licenses.issue` | Give a license to a grant that has none |  | `digital.licenses.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/digital/grants/{grant_id}/restore` | `digital.grants.restore` | Give a buyer's access back |  | `digital.grants.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/digital/grants/{grant_id}/revoke` | `digital.grants.revoke` | Take a buyer's access away |  | `digital.grants.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/digital/licenses` | `digital.licenses.list` | List the store's licenses (keys sealed) |  | `digital.licenses.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/digital/licenses/{license_id}/activations/{activation_id}/deactivate` | `digital.activations.deactivate` | Release one device of a license |  | `digital.licenses.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/digital/licenses/{license_id}/change` | `digital.licenses.change` | Suspend, revoke, reactivate, extend, transfer or free a license |  | `digital.licenses.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/digital/licenses/{license_id}/reveal` | `digital.licenses.reveal` | Open a license's key and devices (audited) |  | `digital.licenses.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/digital/metrics` | `digital.metrics.get` | Totals of the store's digital goods |  | `digital.products.read` | store |  |  |
| GET | `/v1/stores/{store_id}/digital/products` | `digital.products.list` | List the store's digital products |  | `digital.products.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/digital/products` | `digital.products.create` | Make a catalogue product a digital one |  | `digital.products.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/digital/products/{digital_product_id}` | `digital.products.get` | A digital product with its builds |  | `digital.products.read` | store |  |  |
| PUT | `/v1/stores/{store_id}/digital/products/{digital_product_id}` | `digital.products.update` | Change a digital product |  | `digital.products.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/digital/products/{digital_product_id}/licenses/generate` | `digital.licenses.generate` | Fill a product's key pool with generated keys |  | `digital.licenses.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/digital/products/{digital_product_id}/licenses/import` | `digital.licenses.import` | Import keys into a product's pool (CSV or one per line) |  | `digital.licenses.import` | store | sim |  |
| POST | `/v1/stores/{store_id}/digital/products/{digital_product_id}/releases` | `digital.releases.create` | Add a build: sign its upload, or point to an external file |  | `digital.products.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/digital/releases/{release_id}/complete` | `digital.releases.complete` | Confirm a build's bytes arrived and publish it |  | `digital.products.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/digital/releases/{release_id}/withdraw` | `digital.releases.withdraw` | Stop offering a build |  | `digital.products.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/digital/settings` | `digital.settings.get` | What the store has switched on for digital goods |  | `digital.products.read` | store |  |  |
| GET | `/v1/stores/{store_id}/dispute-exports` | `returns.disputes.export` | Export the store's disputes |  | `returns.disputes.read` | store |  |  |
| GET | `/v1/stores/{store_id}/disputes` | `returns.disputes.list` | List the store's disputes |  | `returns.disputes.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/disputes/{dispute_id}` | `returns.disputes.get` | Read a dispute |  | `returns.disputes.read` | store |  |  |
| POST | `/v1/stores/{store_id}/disputes/{dispute_id}/appeal` | `returns.disputes.appeal` | Appeal the decision on a dispute |  | `returns.disputes.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/disputes/{dispute_id}/decide` | `returns.disputes.decide` | Decide a dispute |  | `returns.disputes.decide` | store | sim |  |
| GET | `/v1/stores/{store_id}/disputes/{dispute_id}/evidence` | `returns.disputes.evidence` | List the evidence of a dispute |  | `returns.disputes.read` | store |  |  |
| POST | `/v1/stores/{store_id}/disputes/{dispute_id}/evidence` | `returns.disputes.addEvidence` | Attach evidence to a dispute |  | `returns.disputes.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/disputes/{dispute_id}/evidence/{evidence_id}/file` | `returns.disputes.evidenceFile` | Open a file of the evidence of a dispute |  | `returns.disputes.read` | store |  |  |
| POST | `/v1/stores/{store_id}/disputes/{dispute_id}/respond` | `returns.disputes.respond` | Answer a dispute |  | `returns.disputes.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/escrows` | `payouts.escrows.list` | List the store's escrows |  | `payouts.settlements.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/escrows/statement` | `payouts.statement.refunds` | Read the store's refund statement |  | `payouts.settlements.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/escrows/{escrow_id}/block` | `payouts.escrows.block` | Block an escrow |  | `payouts.escrows.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/escrows/{escrow_id}/release` | `payouts.escrows.release` | Release an escrow now |  | `payouts.escrows.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/fiscal-documents` | `tax.documents.list` | List the fiscal documents of a store |  | `tax.documents.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/fiscal-documents/{document_id}` | `tax.documents.get` | Get a fiscal document |  | `tax.documents.read` | store |  |  |
| GET | `/v1/stores/{store_id}/fiscal/cfop-check` | `tax.cfopRules.check` | Simular o CFOP de um item |  | `tax.store_settings.read` | store |  |  |
| POST | `/v1/stores/{store_id}/fiscal/cfop-rule-imports` | `tax.storeCfopRules.import` | Import a store's CFOP rule overrides |  | `tax.cfop_rules.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/fiscal/cfop-rules` | `tax.storeCfopRules.list` | Listar as regras de CFOP que valem para a loja |  | `tax.store_settings.read` | store |  | sim |
| PUT | `/v1/stores/{store_id}/fiscal/cfop-rules` | `tax.storeCfopRules.put` | Sobrescrever uma regra de CFOP na loja |  | `tax.cfop_rules.manage` | store | sim |  |
| DELETE | `/v1/stores/{store_id}/fiscal/cfop-rules/{rule_id}` | `tax.storeCfopRules.delete` | Apagar a sobrescrita de uma regra de CFOP da loja |  | `tax.cfop_rules.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/fiscal/credentials` | `tax.credentials.list` | Listar as credenciais fiscais da loja |  | `tax.credentials.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/fiscal/credentials/{provider}/certificate` | `tax.credentials.setCertificate` | Guardar o certificado A1 da loja |  | `tax.credentials.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/fiscal/credentials/{provider}/token` | `tax.credentials.setToken` | Guardar o token BYOK da loja |  | `tax.credentials.manage` | store | sim |  |
| DELETE | `/v1/stores/{store_id}/fiscal/credentials/{provider}/{kind}` | `tax.credentials.retire` | Apagar uma credencial fiscal da loja |  | `tax.credentials.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/fiscal/invalidations` | `tax.invoices.invalidate` | Inutilizar uma faixa de numeração |  | `tax.invoices.invalidate` | store | sim |  |
| GET | `/v1/stores/{store_id}/fiscal/invoices` | `tax.invoices.list` | Listar as notas da loja |  | `tax.invoices.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/fiscal/invoices` | `tax.invoices.issue` | Emitir a nota de um pedido |  | `tax.invoices.issue` | store | sim |  |
| GET | `/v1/stores/{store_id}/fiscal/invoices/{document_id}` | `tax.invoices.get` | Ler uma nota da loja |  | `tax.invoices.read` | store |  |  |
| POST | `/v1/stores/{store_id}/fiscal/invoices/{document_id}/cancel` | `tax.invoices.cancel` | Cancelar uma nota |  | `tax.invoices.cancel` | store | sim |  |
| GET | `/v1/stores/{store_id}/fiscal/invoices/{document_id}/cfop` | `tax.invoices.cfop` | Ler o CFOP congelado dos itens da nota |  | `tax.invoices.read` | store |  |  |
| POST | `/v1/stores/{store_id}/fiscal/invoices/{document_id}/corrections` | `tax.invoices.correct` | Emitir carta de correção |  | `tax.invoices.correct` | store | sim |  |
| GET | `/v1/stores/{store_id}/fiscal/invoices/{document_id}/files/{kind}` | `tax.invoices.download` | Baixar XML ou DANFE/DANFSE |  | `tax.invoices.read` | store |  |  |
| POST | `/v1/stores/{store_id}/fiscal/invoices/{document_id}/reissue` | `tax.invoices.reissue` | Reenviar uma nota rejeitada |  | `tax.invoices.issue` | store | sim |  |
| GET | `/v1/stores/{store_id}/fiscal/orders/{seller_order_id}/invoices` | `tax.orderInvoices.list` | Notas de um pedido da loja |  | `tax.invoices.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/fiscal/pending-products` | `tax.productFiscal.pending` | Listar os produtos sem dado fiscal |  | `tax.product_fiscal.read` | store |  | sim |
| DELETE | `/v1/stores/{store_id}/fiscal/price` | `tax.storePrice.delete` | Apagar o preço por nota da loja |  | `tax.fiscal_settings.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/fiscal/price` | `tax.storePrice.get` | Ler o preço por nota da loja |  | `tax.store_settings.read` | store |  |  |
| PUT | `/v1/stores/{store_id}/fiscal/price` | `tax.storePrice.put` | Definir o preço por nota da loja |  | `tax.fiscal_settings.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/fiscal/product-imports` | `tax.productFiscal.import` | Importar dados fiscais em massa |  | `tax.product_fiscal.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/fiscal/products/{product_id}` | `tax.productFiscal.get` | Ler os dados fiscais de um produto |  | `tax.product_fiscal.read` | store |  |  |
| PUT | `/v1/stores/{store_id}/fiscal/products/{product_id}` | `tax.productFiscal.put` | Trocar os dados fiscais de um produto |  | `tax.product_fiscal.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/fiscal/settings` | `tax.storeSettings.get` | Ler a configuração fiscal efetiva da loja |  | `tax.store_settings.read` | store |  |  |
| PUT | `/v1/stores/{store_id}/fiscal/settings` | `tax.storeSettings.put` | Trocar a configuração fiscal da loja |  | `tax.store_settings.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/loyalty/gift-card-imports` | `loyalty.giftCards.import` | Importar vales-presente |  | `loyalty.giftcards.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/loyalty/gift-cards` | `loyalty.giftCards.list` | Vales-presente da loja |  | `loyalty.giftcards.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/loyalty/gift-cards` | `loyalty.giftCards.issue` | Emitir vale-presente |  | `loyalty.giftcards.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/loyalty/gift-cards/{gift_card_id}/disable` | `loyalty.giftCards.disable` | Desativar vale-presente |  | `loyalty.giftcards.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/loyalty/program` | `loyalty.storeProgram.get` | Programa de fidelidade da loja |  | `loyalty.program.read` | store |  |  |
| GET | `/v1/stores/{store_id}/manual-payments` | `payments.manualPayments.list` | List manual payments to confirm |  | `payments.payments.read` | store |  |  |
| GET | `/v1/stores/{store_id}/message-metrics` | `orders.messages.metrics` | Conversation response time |  | `orders.messages.read` | store |  |  |
| GET | `/v1/stores/{store_id}/metrics/breakdown` | `reporting.storeMetrics.breakdown` | My store's traffic by one dimension |  | `reporting.reports.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/metrics/events` | `reporting.storeMetrics.events` | My store's raw events |  | `reporting.reports.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/metrics/live` | `reporting.storeMetrics.live` | Who is in my store now |  | `reporting.reports.read` | store |  |  |
| GET | `/v1/stores/{store_id}/metrics/overview` | `reporting.storeMetrics.overview` | My store's KPIs |  | `reporting.reports.read` | store |  |  |
| GET | `/v1/stores/{store_id}/metrics/places` | `reporting.storeMetrics.places` | Where my store's visitors are |  | `reporting.reports.read` | store |  |  |
| GET | `/v1/stores/{store_id}/my-disputes` | `returns.myDisputes.list` | List the disputes of my order |  | `returns.mydisputes.write` | store |  |  |
| POST | `/v1/stores/{store_id}/my-disputes` | `returns.myDisputes.open` | Open a dispute over my order |  | `returns.mydisputes.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/my-disputes/{dispute_id}` | `returns.myDisputes.get` | Read my dispute |  | `returns.mydisputes.write` | store |  |  |
| POST | `/v1/stores/{store_id}/my-disputes/{dispute_id}/appeal` | `returns.myDisputes.appeal` | Appeal the decision on my dispute |  | `returns.mydisputes.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/my-disputes/{dispute_id}/cancel` | `returns.myDisputes.cancel` | Withdraw my dispute |  | `returns.mydisputes.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/my-disputes/{dispute_id}/escalate` | `returns.myDisputes.escalate` | Take my dispute to the platform |  | `returns.mydisputes.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/my-disputes/{dispute_id}/evidence` | `returns.myDisputes.evidence` | List the evidence of my dispute |  | `returns.mydisputes.write` | store |  |  |
| POST | `/v1/stores/{store_id}/my-disputes/{dispute_id}/evidence` | `returns.myDisputes.addEvidence` | Attach evidence to my dispute |  | `returns.mydisputes.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/my-disputes/{dispute_id}/evidence/{evidence_id}/file` | `returns.myDisputes.evidenceFile` | Open a file of the evidence of my dispute |  | `returns.mydisputes.write` | store |  |  |
| GET | `/v1/stores/{store_id}/my-purchases` | `orders.purchases.list` | List my purchases |  | `orders.purchases.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/my-returns` | `returns.myReturns.list` | List my returns |  | `returns.mine.write` | store |  | sim |
| POST | `/v1/stores/{store_id}/my-returns` | `returns.myReturns.create` | Ask to return part of my order |  | `returns.mine.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/my-returns/withdrawal` | `returns.myWithdrawal.get` | Read the withdrawal right of my order |  | `returns.mine.write` | store |  |  |
| POST | `/v1/stores/{store_id}/my-returns/{request_id}/cancel` | `returns.myReturns.cancel` | Cancel my return request |  | `returns.mine.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/on-delivery-payments` | `payments.onDelivery.list` | List payments to receive on delivery |  | `payments.payments.read` | store |  |  |
| GET | `/v1/stores/{store_id}/order-conversations` | `orders.conversations.list` | List the order conversations of the store |  | `orders.messages.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/order-exports` | `orders.sellerOrders.export` | Export orders |  | `orders.orders.read` | store |  |  |
| DELETE | `/v1/stores/{store_id}/order-messages/{message_id}` | `orders.messages.purge` | Delete an order message for good |  | `orders.messages.purge` | store | sim |  |
| POST | `/v1/stores/{store_id}/order-messages/{message_id}/moderate` | `orders.messages.moderate` | Release or hide an order message |  | `orders.messages.moderate` | store | sim |  |
| GET | `/v1/stores/{store_id}/orders` | `orders.sellerOrders.list` | List orders |  | `orders.orders.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/orders/{order_id}` | `orders.sellerOrders.get` | Get order |  | `orders.orders.read` | store |  |  |
| POST | `/v1/stores/{store_id}/orders/{order_id}/cancel` | `orders.sellerOrders.cancel` | Cancel order |  | `orders.orders.cancel` | store | sim |  |
| GET | `/v1/stores/{store_id}/orders/{order_id}/fulfillment` | `orders.fulfillment.get` | Get order fulfillment |  | `orders.fulfillment.read` | store |  |  |
| POST | `/v1/stores/{store_id}/orders/{order_id}/fulfillment` | `orders.fulfillment.update` | Mark order preparing or ready |  | `orders.fulfillment.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/orders/{order_id}/messages` | `orders.messages.list` | Read the conversation of an order |  | `orders.messages.read` | store |  |  |
| POST | `/v1/stores/{store_id}/orders/{order_id}/messages` | `orders.messages.post` | Write to the buyer of an order |  | `orders.messages.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/orders/{order_id}/on-delivery/collect` | `orders.onDelivery.collect` | Record the money received on delivery |  | `orders.orders.cancel` | store | sim |  |
| POST | `/v1/stores/{store_id}/orders/{order_id}/on-delivery/refuse` | `orders.onDelivery.refuse` | Record the money not received on delivery |  | `orders.orders.cancel` | store | sim |  |
| GET | `/v1/stores/{store_id}/orders/{seller_order_id}/commission` | `commissions.calculations.get` | Get the commission frozen on a seller order |  | `commissions.calculations.read` | store |  |  |
| POST | `/v1/stores/{store_id}/orders/{seller_order_id}/commission/recalculate` | `commissions.calculations.recalculate` | Recalculate an undefined or ambiguous commission |  | `commissions.calculations.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/orders/{seller_order_id}/refund-decisions` | `commissions.refundDecisions.listByOrder` | Decisões de devolução de um pedido |  | `commissions.refund_decisions.read` | store |  |  |
| GET | `/v1/stores/{store_id}/payment-exports` | `payments.payments.export` | Export the store's payments |  | `payments.payments.read` | store |  |  |
| GET | `/v1/stores/{store_id}/payment-providers/credentials` | `payments.storeCredentials.list` | List store credentials |  | `payments.credentials.read` | store |  | sim |
| DELETE | `/v1/stores/{store_id}/payment-providers/{provider}/credential` | `payments.storeCredentials.retire` | Retire the store credential |  | `payments.credentials.manage` | store | sim |  |
| PUT | `/v1/stores/{store_id}/payment-providers/{provider}/credential` | `payments.storeCredentials.set` | Set the store credential |  | `payments.credentials.manage` | store | sim |  |
| PUT | `/v1/stores/{store_id}/payment-providers/{provider}/credential/environment` | `payments.storeCredentials.switchEnvironment` | Switch the store credential environment |  | `payments.credentials.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/payment-providers/{provider}/credential/reveal` | `payments.storeCredentials.reveal` | Show the store webhook secret again |  | `payments.credentials.reveal` | store |  |  |
| POST | `/v1/stores/{store_id}/payment-providers/{provider}/credential/test` | `payments.storeCredentials.test` | Test the store credential |  | `payments.credentials.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/payment-providers/{provider}/credential/test-draft` | `payments.storeCredentials.testDraft` | Test a store credential before saving it |  | `payments.credentials.manage` | store | sim |  |
| GET | `/v1/stores/{store_id}/payments` | `payments.payments.list` | List the store's payments |  | `payments.payments.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/payments/card-tokens` | `payments.cards.create` | Tokenize a card at the store's provider |  | `checkout.checkouts.create` | store |  |  |
| GET | `/v1/stores/{store_id}/payments/installments` | `payments.installments.quote` | Quote installments |  | `payments.payments.read` | store |  |  |
| GET | `/v1/stores/{store_id}/payments/on-delivery` | `payments.onDelivery.rules` | Payment on delivery rules |  | `payments.payments.read` | store |  |  |
| GET | `/v1/stores/{store_id}/payments/{payment_id}` | `payments.payments.get` | Get payment |  | `payments.payments.read` | store |  |  |
| POST | `/v1/stores/{store_id}/payments/{payment_id}/anticipation-simulation` | `payments.anticipations.simulate` | Simula a antecipação de um pagamento |  | `payments.anticipations.read` | store | sim |  |
| POST | `/v1/stores/{store_id}/payments/{payment_id}/anticipations` | `payments.anticipations.request` | Pede a antecipação de um pagamento |  | `payments.anticipations.manage` | store | sim |  |
| POST | `/v1/stores/{store_id}/payments/{payment_id}/cancel` | `payments.payments.cancel` | Cancel an unpaid charge |  | `payments.payments.cancel` | store | sim |  |
| POST | `/v1/stores/{store_id}/payments/{payment_id}/capture` | `payments.payments.capture` | Capture payment |  | `payments.payments.capture` | store | sim |  |
| POST | `/v1/stores/{store_id}/payments/{payment_id}/manual-confirmation` | `payments.manualPayments.confirm` | Confirm a manual payment |  | `payments.manual_payments.confirm` | store | sim |  |
| POST | `/v1/stores/{store_id}/payments/{payment_id}/manual-rejection` | `payments.manualPayments.reject` | Reject a manual payment |  | `payments.manual_payments.confirm` | store | sim |  |
| POST | `/v1/stores/{store_id}/payments/{payment_id}/refund` | `payments.payments.refund` | Refund payment |  | `payments.payments.refund` | store | sim |  |
| POST | `/v1/stores/{store_id}/payments/{payment_id}/resolve` | `payments.payments.resolve` | Resolve payment |  | `payments.payments.capture` | store | sim |  |
| POST | `/v1/stores/{store_id}/payments/{payment_id}/void` | `payments.payments.void` | Void payment |  | `payments.payments.capture` | store | sim |  |
| GET | `/v1/stores/{store_id}/payout-accounts` | `payouts.accounts.list` | List the store's provider accounts |  | `payouts.wallets.read` | store |  |  |
| POST | `/v1/stores/{store_id}/payout-accounts` | `payouts.accounts.set` | Set the store's provider account |  | `payouts.wallets.write` | store | sim |  |
| PUT | `/v1/stores/{store_id}/payout-accounts/{provider}/status` | `payouts.accounts.status` | Activate or disable the store's provider account |  | `payouts.wallets.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/performance/ads` | `reporting.performance.ads` | My store's ads |  | `reporting.reports.read` | store |  |  |
| GET | `/v1/stores/{store_id}/performance/benchmark` | `reporting.performance.benchmark` | My store against the average |  | `reporting.reports.read` | store |  |  |
| GET | `/v1/stores/{store_id}/performance/funnel` | `reporting.performance.funnel` | My store's funnel |  | `reporting.reports.read` | store |  |  |
| GET | `/v1/stores/{store_id}/performance/products` | `reporting.performance.products` | My products' performance |  | `reporting.reports.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/performance/try-on` | `reporting.performance.tryOn` | My try-on conversion |  | `reporting.reports.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/reports/commissions` | `reporting.commissions.list` | Daily commissions |  | `reporting.reports.read` | store |  |  |
| POST | `/v1/stores/{store_id}/reports/exports` | `reporting.exports.create` | Export a report |  | `reporting.exports.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/reports/exports/{job_id}` | `reporting.exports.download` | Download a finished export |  | `reporting.reports.read` | store |  |  |
| GET | `/v1/stores/{store_id}/reports/sales` | `reporting.sales.list` | Daily sales |  | `reporting.reports.read` | store |  |  |
| GET | `/v1/stores/{store_id}/reports/shipments` | `reporting.shipments.list` | Daily shipments |  | `reporting.reports.read` | store |  |  |
| GET | `/v1/stores/{store_id}/return-exports` | `returns.requests.export` | Export return requests |  | `returns.requests.read` | store |  |  |
| GET | `/v1/stores/{store_id}/returns` | `returns.requests.list` | List return requests |  | `returns.requests.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/returns` | `returns.requests.create` | Open a return request |  | `returns.requests.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/returns-withdrawal` | `returns.withdrawal.get` | Read the withdrawal right of an order |  | `returns.requests.read` | store |  |  |
| GET | `/v1/stores/{store_id}/returns/{request_id}` | `returns.requests.get` | Get a return request with its history |  | `returns.requests.read` | store |  |  |
| POST | `/v1/stores/{store_id}/returns/{request_id}/cancel` | `returns.requests.cancel` | Cancel a return nobody decided |  | `returns.requests.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/returns/{request_id}/decide` | `returns.requests.decide` | Approve or refuse a return |  | `returns.requests.decide` | store | sim |  |
| POST | `/v1/stores/{store_id}/returns/{request_id}/receive` | `returns.requests.receive` | Record what came back |  | `returns.requests.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/returns/{request_id}/refund` | `returns.requests.refund` | Refund a received return |  | `returns.requests.decide` | store | sim |  |
| GET | `/v1/stores/{store_id}/settlement-exports` | `payouts.settlements.export` | Export settlements |  | `payouts.settlements.read` | store |  |  |
| GET | `/v1/stores/{store_id}/settlements` | `payouts.settlements.list` | List settlements |  | `payouts.settlements.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/settlements` | `payouts.settlements.record` | Record a settlement |  | `payouts.settlements.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/settlements/balance` | `payouts.balances.get` | Get settled balance |  | `payouts.settlements.read` | store |  |  |
| GET | `/v1/stores/{store_id}/settlements/holds` | `payouts.disputeHolds.list` | List repasses held by disputes |  | `payouts.settlements.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/settlements/{settlement_id}` | `payouts.settlements.get` | Get settlement |  | `payouts.settlements.read` | store |  |  |
| GET | `/v1/stores/{store_id}/shipments` | `shipping.shipments.list` | List shipments |  | `shipping.shipments.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/shipments` | `shipping.shipments.create` | Ship an order |  | `shipping.shipments.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/shipments/{shipment_id}` | `shipping.shipments.get` | Get a shipment |  | `shipping.shipments.read` | store |  |  |
| POST | `/v1/stores/{store_id}/shipments/{shipment_id}/cancel` | `shipping.shipments.cancel` | Cancel a shipment |  | `shipping.shipments.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/shipments/{shipment_id}/pickup` | `shipping.shipments.pickup` | Move a pickup along |  | `shipping.shipments.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/shipments/{shipment_id}/track` | `shipping.shipments.track` | Refresh tracking |  | `shipping.shipments.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/shipping/pickup-point-imports` | `shipping.pickupPoints.import` | Import pickup points |  | `shipping.quotes.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/shipping/pickup-points` | `shipping.pickupPoints.list` | List the pickup points |  | `shipping.quotes.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/shipping/pickup-points` | `shipping.pickupPoints.create` | Add a pickup point |  | `shipping.quotes.write` | store | sim |  |
| DELETE | `/v1/stores/{store_id}/shipping/pickup-points/{point_id}` | `shipping.pickupPoints.delete` | Remove a pickup point |  | `shipping.quotes.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/shipping/pickup-points/{point_id}` | `shipping.pickupPoints.get` | Read a pickup point |  | `shipping.quotes.read` | store |  |  |
| PUT | `/v1/stores/{store_id}/shipping/pickup-points/{point_id}` | `shipping.pickupPoints.update` | Rewrite a pickup point |  | `shipping.quotes.write` | store | sim |  |
| POST | `/v1/stores/{store_id}/shipping/quotes` | `shipping.quotes.create` | Quote shipping |  | `shipping.quotes.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/shipping/quotes/{quote_id}` | `shipping.quotes.get` | Get a shipping quote |  | `shipping.quotes.read` | store |  |  |
| GET | `/v1/stores/{store_id}/subscription-plans` | `subscriptions.plans.list` | List the store's subscription plans |  | `subscriptions.plans.read` | store |  | sim |
| POST | `/v1/stores/{store_id}/subscription-plans` | `subscriptions.plans.create` | Create a subscription plan |  | `subscriptions.plans.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/subscription-plans/{plan_id}` | `subscriptions.plans.get` | Read a subscription plan |  | `subscriptions.plans.read` | store |  |  |
| PUT | `/v1/stores/{store_id}/subscription-plans/{plan_id}` | `subscriptions.plans.update` | Edit a subscription plan |  | `subscriptions.plans.write` | store | sim |  |
| GET | `/v1/stores/{store_id}/subscription-settings` | `subscriptions.settings.get` | Whether the store can sell subscriptions |  | `subscriptions.plans.read` | store |  |  |
| GET | `/v1/stores/{store_id}/subscriptions` | `subscriptions.subscriptions.list` | List the store's subscribers |  | `subscriptions.subscriptions.read` | store |  | sim |
| GET | `/v1/stores/{store_id}/subscriptions/{subscription_id}` | `subscriptions.subscriptions.get` | Read a subscription with its cycles |  | `subscriptions.subscriptions.read` | store |  |  |
| POST | `/v1/stores/{store_id}/subscriptions/{subscription_id}/cancel` | `subscriptions.subscriptions.cancel` | Cancel a subscription |  | `subscriptions.subscriptions.write` | store | sim |  |

